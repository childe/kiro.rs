# 入站图片缩放结果跨请求缓存 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 同一张入站图片跨请求只缩放一次（进程内按字节记账的 LRU 缓存），并让 `peek_dimensions` 不再为整张图分配解码缓冲；发给上游的内容与现在逐字节一致。

**Architecture:** 新增 `src/image_resize/cache.rs`（`ImageKind` / `CacheKey` / `CachedOutcome` / `ImageCache`，纯数据结构，不碰图片编解码）。`src/image_resize.rs` 新增 `maybe_shrink_image_cached`：查缓存，未命中时调用原 `maybe_shrink_image` 并写回；全局缓存用 `OnceLock` 包一层，测试用独立的 `ImageCache::new(n)` 实例并注入缩放函数计数。`converter.rs` 的 `extract_kiro_image` 改为保留 sha256 原始 32 字节并调用新入口。`peek_dimensions` 改为前缀解码 + 分块校验，失败回退旧逻辑。

**Tech Stack:** Rust 2024 edition，`image` 0.25，`base64` 0.22（`Engine::decode_slice`），`sha2` 0.10，`hex` 0.4，`parking_lot` 0.12（均已在 Cargo.toml，不新增依赖）。

**Spec:** `docs/superpowers/specs/2026-12-01-image-shrink-cache-design.md`（实现前先读全文）

## Global Constraints

- 不新增 crate 依赖；锁用 `parking_lot::Mutex`。
- `maybe_shrink_image` 本身保持不变，现有 `image_resize` 与 `converter` 测试全部保持通过、不得修改断言。
- 缓存命中时返回的 `ProcessedImage` 与不开缓存时逐字段一致（`format` / `data_base64` / `was_resized` / `original_bytes` / `final_bytes`）。
- key = `(content_digest: [u8; 32], format: ImageKind, cfg.enabled, cfg.max_long_side, cfg.max_bytes, cfg.jpeg_quality)`；`format` 映射不到 `ImageKind` 时不查也不写缓存。
- 缓存上限环境变量 `KIRO_RS_IMAGE_CACHE_MAX_BYTES`，默认 64MB（取 `64 * 1024 * 1024` = `67108864`），进程内首次使用时读一次（`OnceLock`）；`0` 关闭缓存；单条记账超过上限不入缓存。
- 记账：`Resized` 记 `data_base64.len()` + `ENTRY_OVERHEAD`；`Passthrough` 只记 `ENTRY_OVERHEAD`。`ENTRY_OVERHEAD` 初值 256，由 `size_of` 测试核对（见 Task 1）。
- 锁只在查找 / 插入时持有，缩放过程中不持锁。
- 命中 / 未命中打 `debug` 日志，target `kiro_rs::image_resize`；不新增指标。
- 不做 `spawn_blocking`、不做并发首次请求合并、不持久化、不改缩放算法 / 阈值 / 输出格式。
- `peek_dimensions` 对整串 base64 的成败判定必须与 `BASE64.decode(data_base64)` 完全一致；`estimate_image_tokens` 结果不变（整串非法时返回保底 1600）。
- 产物（代码、注释、文档、commit message）里不得出现任何公司内部信息。
- 格式化：只对本计划改动的 Rust 文件运行 `rustfmt --edition 2024 <file>`；不要对 `src/anthropic/converter.rs` 整文件运行 rustfmt（该文件有大量既有未格式化行，会产生无关 diff），手工保持其改动行格式。

## Review Focus

1. 多线程同时 `get` / `insert`（tokio 多 worker 并发请求）：条目数与 LRU 节点数始终相等，记账字节数等于各条目记账之和 —— 测试加在 Task 1。
2. 同一份字节被声明成不同格式（`png` 与 `jpeg` 标签）：两者不共享条目，各自结果与不缓存时一致 —— 测试加在 Task 2。
3. `KIRO_RS_IMAGE_CACHE_MAX_BYTES` 取值非法（`abc`、`-1`、空串）：回退默认 64MB，不 panic —— 测试加在 Task 2。
4. 声明格式大小写混用（`PNG`）：走缓存路径的结果与 `maybe_shrink_image` 一致，且与小写 `png` 命中同一条目 —— 测试加在 Task 2。
5. base64 长度恰好落在 64KB 边界附近（65535 / 65536 / 65537 / 65540 字节，以及非 4 倍数长度）：新 `peek_dimensions` 与整张解码结果一致 —— 测试加在 Task 3。

---

### Task 1: 字节限容的 LRU 缓存数据结构

**Files:**
- Create: `src/image_resize/cache.rs`
- Modify: `src/image_resize.rs:22-42`（加 `mod cache;`；`ResizeConfig` 派生加 `PartialEq, Eq, Hash`）

**Interfaces:**
- Consumes: `crate::image_resize::{ResizeConfig, ProcessedImage}`（已存在）
- Produces（全部 `pub(crate)`，在 `crate::image_resize::cache` 下）：
  - `enum ImageKind { Png, Jpeg, Gif, Webp }`，派生 `Debug, Clone, Copy, PartialEq, Eq, Hash`
    - `fn parse(s: &str) -> Option<ImageKind>`：大小写不敏感；`"png"` / `"jpeg"` / `"gif"` / `"webp"` 映射，其余（含 `"jpg"`）返回 `None`
    - `fn as_str(self) -> &'static str`：返回 `"png"` / `"jpeg"` / `"gif"` / `"webp"`
  - `struct CacheKey { digest: [u8; 32], format: ImageKind, cfg: ResizeConfig }`，字段 `pub(crate)`，派生 `Debug, Clone, Copy, PartialEq, Eq, Hash`
  - `enum CachedOutcome { Passthrough { format: ImageKind }, Resized { format: ImageKind, data_base64: Arc<str>, original_bytes: usize } }`，派生 `Debug, Clone, PartialEq, Eq`
    - `fn from_processed(p: &ProcessedImage) -> Option<CachedOutcome>`：`was_resized == false` → `Passthrough`；`true` → `Resized`（`original_bytes` 取 `p.original_bytes`）；`p.format` 解析不成 `ImageKind` 时返回 `None`
    - `fn to_processed(&self, input_base64: &str) -> ProcessedImage`：`Passthrough` → 数据复制自 `input_base64`，`was_resized=false`，`original_bytes = final_bytes = input_base64.len()`；`Resized` → 数据取自缓存，`was_resized=true`，`final_bytes = data_base64.len()`
    - `fn charge(&self) -> usize`：按 Global Constraints 的记账规则
  - `const ENTRY_OVERHEAD: usize`
  - `struct ImageCache`
    - `fn new(max_bytes: usize) -> ImageCache`
    - `fn max_bytes(&self) -> usize`
    - `fn get(&self, key: &CacheKey) -> Option<CachedOutcome>`：命中时刷新 LRU 顺序
    - `fn insert(&self, key: CacheKey, value: CachedOutcome)`
    - `#[cfg(test)] fn stats(&self) -> (usize /*map len*/, usize /*order len*/, usize /*used_bytes*/)`

内部结构按 spec：`parking_lot::Mutex<Inner>`，`Inner { map: HashMap<CacheKey, (CachedOutcome, u64)>, order: BTreeMap<u64, CacheKey>, next_tick: u64, used_bytes: usize }`。

`insert` 的语义（spec 未逐条写出代码，这里定死）：
1. `max_bytes == 0` 或 `value.charge() > max_bytes` → 直接返回，不动已有条目。
2. key 已存在 → 从 `order` 删除旧 tick，`used_bytes` 减旧条目 charge。
3. 分配新 tick，写入 `map` 与 `order`，`used_bytes` 加新 charge。
4. 当 `used_bytes > max_bytes` 时从 `order` 最小 tick 开始淘汰（同时删 `map`、减记账）。新条目 tick 最大且 charge ≤ 上限，不会淘汰自己。

`get` 命中时：删旧 tick、分配新 tick、更新 `map` 中的 tick 与 `order`，返回 value 的 clone（`Arc` 克隆，不复制数据）。

- [ ] **Step 1: 写失败测试（`src/image_resize/cache.rs` 的 `#[cfg(test)] mod tests`）**

测试辅助：`fn key(n: u8) -> CacheKey`（digest 全填 `n`，格式 `Png`，cfg 为 `ResizeConfig { enabled: true, max_long_side: 1568, max_bytes: 400_000, jpeg_quality: 85 }`）；`fn resized(len: usize) -> CachedOutcome`（`data_base64` 为 `"A".repeat(len)`，`original_bytes: 999`）。

```rust
#[test]
fn image_kind_parse_roundtrip() {
    for s in ["png", "jpeg", "gif", "webp"] {
        assert_eq!(ImageKind::parse(s).unwrap().as_str(), s);
    }
    assert_eq!(ImageKind::parse("PNG"), Some(ImageKind::Png));
    assert_eq!(ImageKind::parse("jpg"), None);
    assert_eq!(ImageKind::parse("bmp"), None);
}

#[test]
fn charge_follows_accounting_rule() {
    assert_eq!(CachedOutcome::Passthrough { format: ImageKind::Png }.charge(), ENTRY_OVERHEAD);
    assert_eq!(resized(1000).charge(), 1000 + ENTRY_OVERHEAD);
}

#[test]
fn entry_overhead_covers_fixed_structures() {
    use std::mem::size_of;
    // HashMap 条目 (key, (value, tick)) + BTreeMap 条目 (tick, key)，再加 50% 摊销（哈希表空槽、B 树节点未满）
    let raw = size_of::<CacheKey>() + size_of::<(CachedOutcome, u64)>()
        + size_of::<u64>() + size_of::<CacheKey>();
    assert!(ENTRY_OVERHEAD >= raw + raw / 2, "ENTRY_OVERHEAD={ENTRY_OVERHEAD} raw={raw}");
}

#[test]
fn get_after_insert_hits() // insert(key(1), resized(10)) 后 get(&key(1)) == Some(resized(10))；get(&key(2)) == None

#[test]
fn evicts_least_recently_used_first() {
    // 上限恰好容纳 3 条 resized(100)
    let cache = ImageCache::new(3 * (100 + ENTRY_OVERHEAD));
    cache.insert(key(1), resized(100));
    cache.insert(key(2), resized(100));
    cache.insert(key(3), resized(100));
    assert!(cache.get(&key(1)).is_some()); // 刷新 1，最旧变成 2
    cache.insert(key(4), resized(100));
    assert!(cache.get(&key(2)).is_none());
    assert!(cache.get(&key(1)).is_some());
    assert!(cache.get(&key(3)).is_some());
    assert!(cache.get(&key(4)).is_some());
    assert_eq!(cache.stats(), (3, 3, 3 * (100 + ENTRY_OVERHEAD)));
}

#[test]
fn oversized_entry_not_cached() // ImageCache::new(500)；insert(key(1), resized(1000)) 后 get 为 None，stats == (0, 0, 0)

#[test]
fn zero_capacity_disables_cache() // ImageCache::new(0)；插入 Passthrough 后 get 为 None，stats == (0, 0, 0)

#[test]
fn reinsert_same_key_keeps_single_entry() {
    let cache = ImageCache::new(1 << 20);
    cache.insert(key(1), resized(100));
    cache.insert(key(1), resized(100));
    assert_eq!(cache.stats(), (1, 1, 100 + ENTRY_OVERHEAD));
}

#[test]
fn concurrent_access_keeps_accounting_consistent() {
    // Review Focus 1：8 个线程各对 key(0..32) 循环 insert(resized(n*10)) + get，共 200 轮；
    // 上限设为约 10 条的大小，迫使并发淘汰
    // 结束后断言：map_len == order_len，且 used_bytes == 对剩余每个 key 调 get 得到的 charge 之和，used_bytes <= max_bytes
}
```

另加 `from_processed` / `to_processed` 往返测试：
- `ProcessedImage { format: "jpeg", data_base64: "abc", was_resized: false, original_bytes: 3, final_bytes: 3 }` → `Passthrough { format: Jpeg }`，`to_processed("abc")` 各字段与原值相等。
- `was_resized: true, format: "jpeg", data_base64: "xyz", original_bytes: 5000, final_bytes: 3` → `Resized`，`to_processed("<任意原图>")` 得到 `data_base64 == "xyz"`、`original_bytes == 5000`、`final_bytes == 3`、`was_resized == true`。
- `format: "tiff"` → `from_processed` 返回 `None`。

`ProcessedImage` 没有派生 `PartialEq`，断言逐字段比较（不要为此修改 `ProcessedImage` 的派生之外的任何东西；如需可给它加 `PartialEq, Eq` 派生，这不改变对外行为）。

- [ ] **Step 2: 运行测试确认失败**

Run: `cargo test image_resize::cache`
Expected: 编译失败，提示 `ImageCache` / `ImageKind` 等未定义。

- [ ] **Step 3: 实现 `src/image_resize/cache.rs`，并在 `src/image_resize.rs` 加 `mod cache;`、给 `ResizeConfig` 派生 `PartialEq, Eq, Hash`**

`entry_overhead_covers_fixed_structures` 若在 256 下失败，把 `ENTRY_OVERHEAD` 调到能通过的最小 64 的倍数，并在常量注释里写明依据。

- [ ] **Step 4: 运行测试确认通过**

Run: `cargo test image_resize`
Expected: 新增测试与既有 `image_resize::tests::*` 全部 PASS。

- [ ] **Step 5: 格式化并提交**

```bash
rustfmt --edition 2024 src/image_resize.rs src/image_resize/cache.rs
git add src/image_resize.rs src/image_resize/cache.rs
git commit -m "feat(image_resize): 新增按字节记账的图片缩放结果 LRU 缓存"
```

---

### Task 2: 带缓存的缩放入口并接入 converter

**Files:**
- Modify: `src/image_resize.rs`（新增入口、全局缓存、测试）
- Modify: `src/anthropic/converter.rs:24`（import）、`:1458-1468`（`extract_kiro_image`）
- Modify: `README.md:787-792`（环境变量表加一行）

**Interfaces:**
- Consumes: Task 1 的 `ImageKind::parse`、`CacheKey`、`CachedOutcome::{from_processed, to_processed}`、`ImageCache::{new, max_bytes, get, insert, stats}`、`ENTRY_OVERHEAD`
- Produces（`src/image_resize.rs`）：
  - `pub fn maybe_shrink_image_cached(cfg: ResizeConfig, format: &str, data_base64: &str, content_digest: [u8; 32]) -> ProcessedImage`
  - `const DEFAULT_CACHE_MAX_BYTES: usize = 64 * 1024 * 1024;`
  - `fn cache_max_bytes_from(raw: Option<&str>) -> usize`：`None` 或 `parse::<usize>()` 失败 → `DEFAULT_CACHE_MAX_BYTES`；否则解析值（`"0"` → 0）
  - `fn global_cache() -> &'static ImageCache`：`static OnceLock<ImageCache>`，首次调用时用 `cache_max_bytes_from(std::env::var("KIRO_RS_IMAGE_CACHE_MAX_BYTES").ok().as_deref())`
  - `fn shrink_with_cache(cache: &ImageCache, cfg: ResizeConfig, format: &str, data_base64: &str, content_digest: [u8; 32], shrink: impl FnOnce(ResizeConfig, &str, &str) -> ProcessedImage) -> ProcessedImage`

`shrink_with_cache` 流程：`ImageKind::parse(format)` 为 `None` 或 `cache.max_bytes() == 0` → 直接 `shrink(cfg, format, data_base64)`；否则组 `CacheKey`，`get` 命中 → `debug!(target: "kiro_rs::image_resize", "image cache hit")` 后 `to_processed(data_base64)`；未命中 → 调 `shrink`（不持锁），`from_processed` 为 `Some` 时 `insert`，打 `debug` "image cache miss"，返回 `shrink` 的结果。`maybe_shrink_image_cached` = `shrink_with_cache(global_cache(), …, maybe_shrink_image)`。

缩放调用计数用注入的 `shrink` 闭包实现（闭包里累加 `Cell<usize>` 再调 `maybe_shrink_image`），不引入全局计数器，避免并行测试互相干扰。

- [ ] **Step 1: 写失败测试（`src/image_resize.rs` 的 `mod tests`）**

辅助：`fn digest_of(s: &str) -> [u8; 32]`（`Sha256::digest(s.as_bytes()).into()`）；`fn counting(n: &Cell<usize>) -> impl FnOnce(ResizeConfig, &str, &str) -> ProcessedImage + '_`（计数后调 `maybe_shrink_image`）；`fn assert_same(a: &ProcessedImage, b: &ProcessedImage)`（五个字段逐一 `assert_eq!`）。`resize_cfg` 取 `ResizeConfig { enabled: true, max_long_side: 1568, max_bytes: 1_000, jpeg_quality: 85 }`，配 `make_png(200, 200)`（base64 远超 1000 字节，必走重编码）。

```rust
#[test]
fn cached_second_call_hits_and_matches() {
    let cache = ImageCache::new(1 << 24);
    let img = make_png(200, 200);
    let n = Cell::new(0);
    let a = shrink_with_cache(&cache, resize_cfg, "png", &img, digest_of(&img), counting(&n));
    let b = shrink_with_cache(&cache, resize_cfg, "png", &img, digest_of(&img), counting(&n));
    assert_eq!(n.get(), 1);
    assert!(a.was_resized);
    assert_same(&a, &b);
    assert_same(&a, &maybe_shrink_image(resize_cfg, "png", &img));
}

#[test]
fn different_config_does_not_share_entry() {
    // 基准 resize_cfg 与 4 个分别只改一个字段的变体：
    // enabled=false / max_long_side=100 / max_bytes=2_000 / jpeg_quality=60
    // 依次各调一次：计数 == 5；每个结果 assert_same 于 maybe_shrink_image(同 cfg)；
    // 再用基准 cfg 调一次：计数仍为 5
}

#[test]
fn passthrough_hit_keeps_corrected_format() {
    // make_jpeg(64, 64) 声明为 "png"，cfg max_bytes 400_000：两次调用计数 == 1，第二次 format == "jpeg"，数据 == 原图
}

#[test]
fn failed_resize_cached_as_passthrough() {
    // "X".repeat(1000)，cfg max_bytes 100：两次调用计数 == 1；第二次 was_resized == false、format == "png"、data == 原串
}

#[test]
fn zero_capacity_cache_always_shrinks() // ImageCache::new(0)：两次调用计数 == 2，结果一致

#[test]
fn unknown_format_bypasses_cache() // 声明 "bmp"：两次调用计数 == 2，cache.stats() == (0, 0, 0)

#[test]
fn same_bytes_different_declared_format_not_shared() {
    // Review Focus 2：同一 make_png(200,200) 分别以 "png" 和 "jpeg" 声明，计数 == 2，各自 assert_same 于 maybe_shrink_image(同参数)
}

#[test]
fn uppercase_format_shares_entry_with_lowercase() {
    // Review Focus 4：先 "PNG" 后 "png"，计数 == 1；两者结果都 assert_same 于 maybe_shrink_image(cfg, "PNG", ..)
}

#[test]
fn cache_max_bytes_env_parsing() {
    // Review Focus 3
    assert_eq!(cache_max_bytes_from(None), DEFAULT_CACHE_MAX_BYTES);
    assert_eq!(cache_max_bytes_from(Some("abc")), DEFAULT_CACHE_MAX_BYTES);
    assert_eq!(cache_max_bytes_from(Some("-1")), DEFAULT_CACHE_MAX_BYTES);
    assert_eq!(cache_max_bytes_from(Some("")), DEFAULT_CACHE_MAX_BYTES);
    assert_eq!(cache_max_bytes_from(Some("0")), 0);
    assert_eq!(cache_max_bytes_from(Some("1048576")), 1_048_576);
    assert_eq!(DEFAULT_CACHE_MAX_BYTES, 67_108_864);
}
```

- [ ] **Step 2: 运行测试确认失败**

Run: `cargo test image_resize::tests`
Expected: 编译失败，`shrink_with_cache` / `cache_max_bytes_from` 未定义。

- [ ] **Step 3: 在 `src/image_resize.rs` 实现上述 Interfaces 中的函数**

- [ ] **Step 4: 改 `extract_kiro_image`（`src/anthropic/converter.rs`）**

把 `let digest = format!("{:x}", hasher.finalize());` 改为先取 `let digest_bytes: [u8; 32] = hasher.finalize().into();`，再 `let digest = hex::encode(digest_bytes);`（与原 `{:x}` 输出同为小写 hex，请求内去重行为不变）。把 `maybe_shrink_image(cfg, &format, &source.data)` 换成 `maybe_shrink_image_cached(cfg, &format, &source.data, digest_bytes)`，import 同步替换。converter 里其余三处 `Sha256` 用法不动。

- [ ] **Step 5: README 环境变量表（`README.md` 第 792 行后）加一行**

```markdown
| `KIRO_RS_IMAGE_CACHE_MAX_BYTES` | `67108864` | 缩放结果跨请求缓存的记账上限（字节，约 64MB），`0` 关闭缓存；进程启动后首次处理图片时读取 |
```

- [ ] **Step 6: 运行测试确认通过**

Run: `cargo test image_resize && cargo test converter`
Expected: 全部 PASS（含既有 converter 测试）。

Run: `cargo build`
Expected: 无新增 warning（`maybe_shrink_image` 仍被 `shrink_with_cache` 与测试使用，不应出现 dead_code）。

- [ ] **Step 7: 格式化并提交**

```bash
rustfmt --edition 2024 src/image_resize.rs src/image_resize/cache.rs
git add src/image_resize.rs src/anthropic/converter.rs README.md
git commit -m "feat(image_resize): converter 改用跨请求缓存的缩放入口"
```

---

### Task 3: `peek_dimensions` 改为前缀解码 + 分块校验

**Files:**
- Modify: `src/image_resize.rs:189-200`（`peek_dimensions`）及其 `mod tests`

**Interfaces:**
- Consumes: 无（独立于 Task 1/2）
- Produces（`src/image_resize.rs`，私有）：
  - `fn read_dimensions(format: &str, bytes: &[u8]) -> Option<(u32, u32)>`：现有 `peek_dimensions` 中「建 `ImageReader`、按 `guess_format` 设格式或猜格式、`into_dimensions`」那段逻辑抽出来
  - `fn peek_dimensions_full_decode(format: &str, data_base64: &str) -> Option<(u32, u32)>`：旧行为（`BASE64.decode` 整串后 `read_dimensions`），作为回退并供测试做对照
  - `fn peek_dimensions(format: &str, data_base64: &str) -> Option<(u32, u32)>`：签名不变，新算法
  - `const PEEK_PREFIX_BYTES: usize = 64 * 1024;`、`const VALIDATE_CHUNK_BYTES: usize = 64 * 1024;`（都是 4 的倍数）

新 `peek_dimensions` 算法（按 spec「peek_dimensions 改为前缀解码」1-6 条）：
1. `let bytes = data_base64.as_bytes();` 只在字节切片上切分。
2. 若 `bytes.len() <= PEEK_PREFIX_BYTES`：整段就是唯一（最后）一块，直接走 `peek_dimensions_full_decode`（与旧逻辑等价，结束）。
3. 否则前缀 = `bytes[..PEEK_PREFIX_BYTES]`，它不是最后一块：含 `b'='` 直接返回 `None`；用 `BASE64.decode_slice` 解进 `vec![0u8; PEEK_PREFIX_BYTES / 4 * 3]`，报错返回 `None`，保留解码结果。
4. 其余 `bytes[PEEK_PREFIX_BYTES..]` 用 `.chunks(VALIDATE_CHUNK_BYTES)` 迭代；非最后一块含 `b'='` 返回 `None`；每块 `decode_slice` 进一个复用的暂存缓冲（长度 `(VALIDATE_CHUNK_BYTES + 3) / 4 * 3`），报错返回 `None`。最后一块交给解码器做 padding 与尾部位校验。
5. 全部通过后 `read_dimensions(format, &prefix_decoded)`；`None` 时回退 `peek_dimensions_full_decode(format, data_base64)`。

- [ ] **Step 1: 写失败测试**

辅助：`fn assert_peek_matches_full(s: &str)` → `assert_eq!(peek_dimensions("png", s), peek_dimensions_full_decode("png", s))`；`fn big_png() -> String` 用 `make_png(1206, 2622)`（base64 远大于 128KB，跨多个校验块）；`fn jpeg_with_big_app_segment(w, h) -> String`：取 `make_jpeg(w, h)` 的原始字节，在 SOI（前 2 字节 `FF D8`）之后插入一个 APP15 段 `FF EF` + 大端长度 `60002u16` + 60000 个 `0x00`，再 base64 编码（编码后前 64KB 落在 APP 段内，前缀读不出尺寸）。

```rust
#[test]
fn peek_prefix_matches_full_decode_for_formats() {
    // big_png、make_jpeg(1500, 900)、以及 make_png/make_jpeg 小图：peek_dimensions 返回真实尺寸，且与 full_decode 一致
    // 另编码一张 WebP（image 0.25 的 WebP 编码器为无损；若不可用则以手写的最小 VP8L 头字节代替），同样断言一致
}

#[test]
fn peek_falls_back_when_jpeg_sof_beyond_prefix() {
    let s = jpeg_with_big_app_segment(300, 200);
    assert!(s.len() > PEEK_PREFIX_BYTES);
    let prefix = BASE64.decode(&s.as_bytes()[..PEEK_PREFIX_BYTES]).unwrap();
    assert_eq!(read_dimensions("jpeg", &prefix), None); // 证明确实走了回退
    assert_eq!(peek_dimensions("jpeg", &s), Some((300, 200)));
}

#[test]
fn peek_rejects_valid_prefix_with_invalid_tail() {
    let mut s = big_png();
    s.push_str("!!!!");
    assert!(BASE64.decode(&s).is_err());
    assert_eq!(peek_dimensions("png", &s), None);
    assert_eq!(estimate_image_tokens("image/png", &s), IMAGE_TOKEN_FALLBACK);
}

#[test]
fn peek_rejects_padding_at_non_last_chunk_end() {
    // 在 big_png 上分别把 [PEEK_PREFIX_BYTES-2 .. PEEK_PREFIX_BYTES] 与
    // [PEEK_PREFIX_BYTES+VALIDATE_CHUNK_BYTES-2 .. +VALIDATE_CHUNK_BYTES] 替换成 "=="
    // 每种：BASE64.decode 失败，peek_dimensions == None
}

#[test]
fn peek_matches_full_on_bad_final_padding() {
    // 构造带 padding 的大 PNG：原始字节末尾追加 0~2 个 0x00，使 raw.len() % 3 != 0（PNG 解码器忽略 IEND 后数据）
    // 变体 a：去掉末尾一个 '='；变体 b：把第一个 '=' 前一个字符改成 'B'（尾部位非零）
    // 每个变体：BASE64.decode 失败，peek_dimensions == None，assert_peek_matches_full
    // 未改动的原串：peek_dimensions 为 Some 且 assert_peek_matches_full
}

#[test]
fn peek_does_not_panic_on_multibyte_at_prefix_boundary() {
    let s = format!("{}é{}", "A".repeat(PEEK_PREFIX_BYTES - 1), "A".repeat(1000));
    assert_eq!(peek_dimensions("png", &s), None);
}

#[test]
fn peek_matches_full_around_prefix_boundary() {
    // Review Focus 5：对 big_png 截取长度 65535、65536、65537、65540、PEEK_PREFIX_BYTES + VALIDATE_CHUNK_BYTES + 1 的前缀，
    // 以及完整串，逐一 assert_peek_matches_full（截断串整串解码可能成败不一，只要求两者一致）
}
```

既有 `estimate_image_tokens_*` 测试不改，必须继续通过。

- [ ] **Step 2: 运行测试确认失败**

Run: `cargo test image_resize::tests::peek`
Expected: 编译失败，`read_dimensions` / `peek_dimensions_full_decode` / `PEEK_PREFIX_BYTES` 未定义。

- [ ] **Step 3: 按上面的算法实现，更新 `peek_dimensions` 的文档注释（说明前缀解码 + 分块校验，不再写「只读文件头、<1ms」）**

- [ ] **Step 4: 运行测试确认通过**

Run: `cargo test image_resize && cargo test cache_metering`
Expected: 全部 PASS（`cache_metering` 里用到 `estimate_image_tokens` 的测试不变）。

- [ ] **Step 5: 全量回归**

Run: `cargo test`
Expected: 全部 PASS，失败数为 0。

- [ ] **Step 6: 格式化并提交**

```bash
rustfmt --edition 2024 src/image_resize.rs src/image_resize/cache.rs
git add src/image_resize.rs
git commit -m "perf(image_resize): peek_dimensions 只保留前缀解码结果读尺寸"
```
