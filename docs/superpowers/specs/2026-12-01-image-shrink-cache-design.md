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
2. `peek_dimensions` 不再为整张图分配解码缓冲：只保留 base64 前缀的解码结果读尺寸，其余部分分块校验后丢弃；解析不出再回退整张解码。整串 base64 的合法性判定与现在完全一致，`estimate_image_tokens`（cache metering 使用）的结果不变。

非目标：

- 不把缩放挪到 `spawn_blocking`。`convert_request` 是同步函数、借用 `&MessagesRequest`，要挪就得把整个转换挪进 blocking 线程，涉及 handlers / responses / websearch 多个调用点；有缓存后每张图只在首次出现时缩放一次，收益很小。
- 不做并发首次请求的合并（两个请求同时带同一张新图时可能各缩放一次，之后都命中缓存）。按 key 合并计算能省下这次重复 CPU，但要引入等待与失败传播，留到观测到冷启动热点后再做。重复插入同一 key 的正确性见「容量与淘汰」。
- 不跨进程共享缓存，不持久化。
- 不改缩放算法、阈值、输出格式。

反目标（出现即视为失败）：缓存导致发给上游的图片内容、格式或顺序与不开缓存时不同；不同配置的结果互相串用；内存无界增长。

## 方案选择

| 方案 | 取舍 | 结论 |
|---|---|---|
| 1. 进程内 LRU，自实现，按字节限容 | 不加依赖；按字节记账预算限容（见「容量与淘汰」）；需自写约百行代码和测试 | **采用** |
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
    content_digest: [u8; 32], // converter 已经算好的 sha256 原始摘要
) -> ProcessedImage
```

`converter.rs` 现在把摘要格式化成 hex 字符串做请求内去重；改为先保留 `finalize()` 的 32 字节结果，hex 字符串由它派生，二者来自同一次哈希。

`maybe_shrink_image` 本身保持不变，现有测试不动。

### key

`(content_digest: [u8; 32], format: ImageKind, cfg.enabled, cfg.max_long_side, cfg.max_bytes, cfg.jpeg_quality)`。

`ImageKind` 是 `Png / Jpeg / Gif / Webp` 四值枚举，由小写后的 `format` 映射。唯一调用方 `converter.rs` 的 `get_image_format` 已把 media type 归一成这四个字符串（`image/jpg` 归一为 `jpeg`）；映射不到的格式不查也不写缓存，直接调用 `maybe_shrink_image`。key 因此是定长的，不含堆分配。

`ResizeConfig` 仍按现状每次从环境变量读取；配置变化后 key 不同，旧条目自然不再命中并被 LRU 淘汰。`ResizeConfig` 需要派生 `PartialEq, Eq, Hash`。

### value

```rust
enum CachedOutcome {
    /// 原样透传：只记最终格式（含 magic bytes 校正后的格式），数据从入参复制
    Passthrough { format: ImageKind },
    /// 重新编码过：保存结果
    Resized { format: ImageKind, data_base64: Arc<str>, original_bytes: usize },
}
```

命中时按入参重建 `ProcessedImage`，与未缓存时的输出逐字段一致（`was_resized` / `original_bytes` / `final_bytes` 都一致）。

透传条目只占几十字节，所以小图（以前每轮都要做一次 `peek_dimensions`）也一起缓存，命中后连读尺寸都省掉。

缩放失败（解码 / 编码报错）的结果是透传原图，同样以 `Passthrough` 缓存：失败对同一输入是确定性的。行为差异：失败的 warn 日志从「每轮一条」变成「每个进程每张图一条」，可接受。

### 容量与淘汰

- 上限是**缓存记账预算**，不是精确的进程内存占用。记账规则：`Resized` 记 `data_base64.len()` + 固定开销；`Passthrough` 只记固定开销。固定开销取保守值 256 字节，需覆盖：`HashMap` 条目里的定长 key 与 value（`CachedOutcome` 的格式也用 `ImageKind`，不存 `String`）、`BTreeMap` 里的 tick 与 key 副本及其节点摊销、哈希表空槽摊销。key 与 value 都是定长的，每条的实际开销有固定上界，记账预算与实际占用只差一个常数倍，不会无界偏离。实现时用 `size_of` 核对 256 字节不小于上述结构之和，否则调大。
- 总量上限默认 64MB，环境变量 `KIRO_RS_IMAGE_CACHE_MAX_BYTES` 配置，进程内首次使用时读取一次（`OnceLock`）。`0` 表示关闭缓存，行为退回到现在的逐次缩放。
- 单条超过上限的结果不入缓存。
- LRU：`HashMap<Key, (CachedOutcome, tick)>` + `BTreeMap<tick, Key>`，命中时刷新 tick，插入后从最旧的开始淘汰直到不超上限。
- 插入已存在的 key（并发首次未命中时两个请求先后插入同一 key）：替换旧 value，同时删除旧 tick 在 `BTreeMap` 中的节点，记账先减旧条目再加新条目。结果是一个 key 只有一个条目、一个 LRU 节点。
- 锁用 `parking_lot::Mutex`，只在查找 / 插入时持有，缩放过程中不持锁。

### peek_dimensions 改为前缀解码

约束：整串 base64 的合法性判定必须与现在的 `BASE64.decode(data_base64)` 完全一致。现在整串解码失败时 `peek_dimensions` 返回 `None`，`estimate_image_tokens` 返回保底 1600 token；如果只看前缀，「合法图片前缀 + 非法尾部」的输入会读出真实尺寸，改变 cache metering 的计量结果。

1. 在 `data_base64.as_bytes()` 上按字节切分，不在 `&str` 上按字节下标切片（避免任意 UTF-8 输入在非字符边界处 panic；非 ASCII 字节本身是非法 base64，交给解码器报错）。
2. 前缀：取前 64KB 字节（截到 4 的倍数；数据更短则取整段），用 `decode_slice` 解码进缓冲，保留结果。
3. 其余部分按 4 的倍数分块，用 `decode_slice` 解码进一个固定大小的暂存缓冲后丢弃，只看是否报错。
4. padding 与尾部位校验：只有最后一块允许出现 `=`，非最后一块含 `=` 直接判失败（整串解码遇到中间的 `=` 会报错；不加这条，分块解码会把块尾的 `=` 当合法 padding 接受）。最后一块交给解码器做正常的 padding 与尾部位校验；总长度不是 4 的倍数的情况也落在最后一块，由解码器按整串解码的同一规则处理。
5. 任一块报错，返回 `None`，与现在整串解码失败的结果相同。
6. 全部校验通过后，把前缀解码结果交给 `ImageReader::into_dimensions`；读不出尺寸时，回退到现在的整张解码逻辑。

省掉的是整张图的解码缓冲分配；解码本身的 CPU 仍是整串一遍。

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
- `peek_dimensions` 合法性兼容：「合法 PNG 前缀（超过 64KB）+ 尾部非法字符」「非最后一块的块尾出现 `=`」「末尾 padding 错误 / 尾部位非零」三类输入，新实现与 `BASE64.decode` 整串解码的成败一致；整串非法时 `estimate_image_tokens` 返回保底 1600。
- `peek_dimensions` 输入在 64KB 处恰好落在多字节 UTF-8 字符中间时不 panic，返回 `None`。
- 同一 key 先后插入两次（模拟并发首次未命中）：缓存里只有一个条目和一个 LRU 节点，记账字节数等于单条的记账值。
- 现有 `image_resize` 与 `converter` 测试全部保持通过。

缓存是进程级全局状态，测试需要可注入的独立缓存实例（内部用 `ImageCache::new(max_bytes)`，全局入口只是一层包装），避免测试之间互相影响。

## 留给实现者

- 全局缓存与可测试实例的具体组织方式。
- 固定开销取值（256 字节）可按实际结构体大小微调。
