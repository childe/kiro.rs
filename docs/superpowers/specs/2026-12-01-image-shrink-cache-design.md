# 入站图片缩放结果跨请求缓存 设计

## 背景与目的

`/v1/messages` 无状态，客户端每轮都重发完整对话历史。历史里的截图（用户粘贴的图片、`tool_result` 里的截图）每一轮都会在 `converter.rs` 的 `extract_kiro_image` 里经过 `maybe_shrink_image`：

- base64 超过 `max_bytes`（默认 400KB）或长边超过 `max_long_side`（默认 1568px）的图片会被完整解码、Lanczos3 缩放、JPEG 编码，超预算时还会降质重编码多轮。单张约 100ms 以上 CPU，且在 tokio worker 上同步执行。
- 现有的 sha256 去重只在单个请求内生效。同一张图在第 4 轮缩放过，第 5 轮又从头再缩放一次。

高负载实例上每分钟有数百个图片块，绝大多数是历史轮次里的重复图片，图片处理成为 CPU 的主要来源之一。

目标：同一张图片跨请求只缩放一次，发给上游的内容与现在逐字节一致。

## 目标 / 非目标

目标：

1. 跨请求缓存 `maybe_shrink_image` 的结果，内存有上限，可配置、可关闭。
2. `peek_dimensions` 只解码 base64 前缀读尺寸，解析不出再回退整张解码。`estimate_image_tokens`（cache metering 使用）随之受益。

非目标：

- 不把缩放挪到 `spawn_blocking`。`convert_request` 是同步函数、借用 `&MessagesRequest`，要挪就得把整个转换挪进 blocking 线程，涉及 handlers / responses / websearch 多个调用点；有缓存后每张图只在首次出现时缩放一次，收益很小。
- 不做并发首次请求的合并（两个请求同时带同一张新图时可能各缩放一次，之后都命中缓存）。
- 不跨进程共享缓存，不持久化。
- 不改缩放算法、阈值、输出格式。

反目标（出现即视为失败）：缓存导致发给上游的图片内容、格式或顺序与不开缓存时不同；不同配置的结果互相串用；内存无界增长。

## 方案选择

| 方案 | 取舍 | 结论 |
|---|---|---|
| 1. 进程内 LRU，自实现，按字节限容 | 不加依赖；容量按真实内存占用算；需自写约百行代码和测试 | **采用** |
| 2. 引入 `lru` / `moka` crate | 代码少；`lru` 只能按条数限容，`moka` 按权重可以但依赖重 | 不采用 |
| 3. 方案 1 + `spawn_blocking` | 见非目标 | 不采用 |

## 设计

### 缓存位置与接口

在 `src/image_resize.rs` 新增带缓存的入口，`converter.rs` 改为调用它：

```rust
pub fn maybe_shrink_image_cached(
    cfg: ResizeConfig,
    format: &str,
    data_base64: &str,
    content_digest: &str, // converter 已经算好的 sha256 hex
) -> ProcessedImage
```

`maybe_shrink_image` 本身保持不变，现有测试不动。

### key

`(content_digest, format 小写, cfg.enabled, cfg.max_long_side, cfg.max_bytes, cfg.jpeg_quality)`。

`ResizeConfig` 仍按现状每次从环境变量读取；配置变化后 key 不同，旧条目自然不再命中并被 LRU 淘汰。`ResizeConfig` 需要派生 `PartialEq, Eq, Hash`。

### value

```rust
enum CachedOutcome {
    /// 原样透传：只记最终格式（含 magic bytes 校正后的格式），数据从入参复制
    Passthrough { format: String },
    /// 重新编码过：保存结果
    Resized { format: String, data_base64: Arc<str>, original_bytes: usize },
}
```

命中时按入参重建 `ProcessedImage`，与未缓存时的输出逐字段一致（`was_resized` / `original_bytes` / `final_bytes` 都一致）。

透传条目只占几十字节，所以小图（以前每轮都要做一次 `peek_dimensions`）也一起缓存，命中后连读尺寸都省掉。

缩放失败（解码 / 编码报错）的结果是透传原图，同样以 `Passthrough` 缓存：失败对同一输入是确定性的。行为差异：失败的 warn 日志从「每轮一条」变成「每个进程每张图一条」，可接受。

### 容量与淘汰

- 按字节记账：`Resized` 记 `data_base64.len()` + 固定开销（key 与结构体，取 256 字节）；`Passthrough` 只记固定开销。
- 总量上限默认 64MB，环境变量 `KIRO_RS_IMAGE_CACHE_MAX_BYTES` 配置，进程内首次使用时读取一次（`OnceLock`）。`0` 表示关闭缓存，行为退回到现在的逐次缩放。
- 单条超过上限的结果不入缓存。
- LRU：`HashMap<Key, (CachedOutcome, tick)>` + `BTreeMap<tick, Key>`，命中时刷新 tick，插入后从最旧的开始淘汰直到不超上限。
- 锁用 `parking_lot::Mutex`，只在查找 / 插入时持有，缩放过程中不持锁。

### peek_dimensions 改为前缀解码

1. 取 base64 前 64KB 字符（截到 4 的倍数；数据更短则取整段），解码后交给 `ImageReader::into_dimensions`。
2. 前缀解码失败或读不出尺寸时，回退到现在的整张解码逻辑。

PNG / GIF / WebP 的尺寸在文件头部；JPEG 的 SOF 段通常在前几 KB，带大 EXIF / ICC 时可能更靠后，此时走回退，结果与现在一致。

### 可观测性

命中 / 未命中打 `debug` 日志（target `kiro_rs::image_resize`），不新增指标。

## 测试

- 同一图片第二次调用命中缓存：输出与第一次逐字段一致，且实际缩放只执行一次（`#[cfg(test)]` 下的缩放调用计数）。
- 配置不同（`max_bytes` / `max_long_side` / `jpeg_quality` / `enabled`）时不命中，结果各自正确。
- 字节上限触发淘汰：最久未用的条目先被淘汰；命中会刷新顺序。
- 单条超上限不入缓存；上限为 0 时不缓存。
- 透传条目命中后保留 magic bytes 校正后的格式。
- 缩放失败的图片缓存为透传，再次调用返回原图。
- `peek_dimensions`：PNG / JPEG / WebP 前缀解码结果与整张解码一致；JPEG 前面塞一个超过 64KB 的 APP 段时回退仍得到正确尺寸。
- 现有 `image_resize` 与 `converter` 测试全部保持通过。

缓存是进程级全局状态，测试需要可注入的独立缓存实例（内部用 `ImageCache::new(max_bytes)`，全局入口只是一层包装），避免测试之间互相影响。

## 留给实现者

- 全局缓存与可测试实例的具体组织方式。
- 固定开销取值（256 字节）可按实际结构体大小微调。
