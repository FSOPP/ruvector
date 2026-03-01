# Performance Review: ruvector Codebase

**Date**: 2026-02-28
**Reviewer**: performance-reviewer (automated agent)
**Scope**: Full codebase

## Summary

Systematic review of the ruvector Rust codebase for performance issues across allocations, algorithms, parallelism, data structures, WASM performance, NAPI-RS performance, and hot path optimization. 24 findings identified.

---

## Findings

### 1. Allocations — Unnecessary Heap Allocations in Hot Paths

#### Finding P-01: Vector cloning in `VectorDB::insert_batch`

- **Location**: `crates/ruvector-core/src/vector_db.rs:162`
- **Impact**: High
- **Detail**: `insert_batch` clones every vector when building the index entries: `entry.vector.clone()`. For large batch inserts (e.g., 100K vectors at 768 dimensions), this doubles memory usage temporarily. The vector data is already stored in `self.storage`, so the index could potentially reference or take ownership instead.
- **Recommendation**: Accept ownership of vectors via `entries.into_iter()` and split the data between storage and index without cloning. Alternatively, have the index accept `&[f32]` slices instead of `Vec<f32>`.

#### Finding P-02: Redundant `VectorId` cloning in HNSW add

- **Location**: `crates/ruvector-core/src/index/hnsw.rs:280-282`
- **Impact**: Medium
- **Detail**: `id.clone()` is called 3 times in `HnswIndex::add` — once for vectors DashMap, once for id_to_idx, once for idx_to_id. Since VectorId is `String`, each clone heap-allocates.
- **Recommendation**: Use `Arc<str>` or intern VectorIds to reduce clone cost.

#### Finding P-03: `Vec<f32>` allocation per search result in `VectorDB::search`

- **Location**: `crates/ruvector-core/src/vector_db.rs:177`
- **Impact**: High
- **Detail**: Every search result gets enriched with the full vector via `storage.get(&result.id)`, cloning the entire vector. If the caller only needs scores/IDs (the common case), this is wasted work.
- **Recommendation**: Make vector retrieval opt-in via a `include_vectors: bool` flag in `SearchQuery`. Only enrich results when requested.

#### Finding P-04: `DashMap` iterator cloning in `FlatIndex::search`

- **Location**: `crates/ruvector-core/src/index/flat.rs:43-44`
- **Impact**: Medium
- **Detail**: `entry.key().clone()` allocates a new String for every vector in the database during search. For brute-force search over N vectors, this is N String allocations per query.
- **Recommendation**: Use numeric IDs internally and only convert at the API boundary.

---

### 2. Algorithms — Complexity and Redundant Computation

#### Finding P-05: O(n*m) deserialization in HNSW index restore

- **Location**: `crates/ruvector-core/src/index/hnsw.rs:208`
- **Impact**: Critical
- **Detail**: During deserialization, for each index entry, a linear scan `state.vectors.iter().find(|(vid, _)| vid == id)` is performed to locate the vector. This is O(n^2) for n vectors. For 100K vectors, this turns a sub-second operation into minutes.
- **Recommendation**: Build a HashMap lookup from `state.vectors` before the insertion loop, or iterate vectors in idx order directly.

#### Finding P-06: `batch_distances` takes `&[Vec<f32>]` instead of `&[&[f32]]`

- **Location**: `crates/ruvector-core/src/distance.rs:89-93`
- **Impact**: Low
- **Detail**: The function signature forces callers to have data in `Vec<f32>` form. Using `&[&[f32]]` or a generic `AsRef<[f32]>` would be more flexible and avoid forcing unnecessary allocations at call sites.
- **Recommendation**: Change signature to accept `&[impl AsRef<[f32]>]`.

#### Finding P-07: k-means clustering clones vectors per iteration

- **Location**: `crates/ruvector-core/src/quantization.rs:575`
- **Impact**: Medium
- **Detail**: In `kmeans_clustering`, every iteration of k-means calls `assignments[nearest].push(vector.clone())`, cloning all training vectors each iteration. For product quantization training with many subspaces and iterations, this is O(iterations * n * d) unnecessary allocations.
- **Recommendation**: Store indices into the original vector array instead of cloning vectors. Use `assignments[nearest].push(idx)` and access `vectors[idx]` when computing centroids.

#### Finding P-08: Cosine distance computes norms redundantly

- **Location**: `crates/ruvector-core/src/distance.rs:55-57`
- **Impact**: Medium
- **Detail**: In the WASM fallback path, `cosine_distance` computes `norm_a` and `norm_b` separately, iterating the vectors 3 times total (dot product, norm_a, norm_b). These could be computed in a single pass.
- **Recommendation**: Use a single-pass loop accumulating `dot`, `norm_a_sq`, and `norm_b_sq` simultaneously.

---

### 3. Parallelism — Missing Rayon/Tokio Opportunities

#### Finding P-09: Sequential HNSW batch insertion

- **Location**: `crates/ruvector-core/src/index/hnsw.rs:317-319`
- **Impact**: High
- **Detail**: `add_batch` inserts vectors sequentially into the HNSW graph with a comment noting "consider restructuring to use hnsw_rs parallel_insert". The hnsw_rs library supports `parallel_insert_data` which would significantly speed up bulk ingestion.
- **Recommendation**: Use `hnsw_rs::Hnsw::parallel_insert_data` for batch insertions. This requires collecting the data outside the write lock and then performing the parallel insert.

#### Finding P-10: Manhattan distance has no SIMD or parallel implementation

- **Location**: `crates/ruvector-core/src/distance.rs:84-86`
- **Impact**: Low
- **Detail**: Unlike Euclidean/Cosine/DotProduct, Manhattan distance has no SimSIMD acceleration path and always uses the scalar fallback.
- **Recommendation**: Add SimSIMD L1 distance or manual SIMD implementation for consistency.

---

### 4. Data Structures — HashMap vs BTreeMap, Cache Layout

#### Finding P-11: DashMap overhead for single-threaded WASM

- **Location**: `crates/ruvector-core/src/index/flat.rs:14`, `crates/ruvector-core/src/storage_memory.rs:14-15`
- **Impact**: Medium
- **Detail**: `FlatIndex` and `MemoryStorage` use `DashMap` even on WASM targets where there is no multi-threading. DashMap's sharding overhead (default 64 shards) and atomic operations are pure overhead in single-threaded contexts.
- **Recommendation**: Use `cfg(target_arch = "wasm32")` to swap DashMap for `HashMap` or `RefCell<HashMap>` on WASM targets.

#### Finding P-12: Three separate DashMaps in HnswInner

- **Location**: `crates/ruvector-core/src/index/hnsw.rs:40-43`
- **Impact**: Medium
- **Detail**: `HnswInner` stores `vectors`, `id_to_idx`, and `idx_to_id` as three separate DashMaps. Since HnswInner is already behind a `RwLock`, these DashMaps provide no additional concurrency benefit — they just add sharding/atomic overhead. Additionally, bi-directional ID mapping could be a single `Vec` (indexed by idx) plus one HashMap.
- **Recommendation**: Replace with plain `HashMap`s since the parent `RwLock` already provides thread safety. Use a `Vec<(VectorId, Vec<f32>)>` indexed by `usize` for idx_to_id and vectors, with a single `HashMap<VectorId, usize>` for id_to_idx.

#### Finding P-13: MemoryStorage uses separate DashMaps for vectors and metadata

- **Location**: `crates/ruvector-core/src/storage_memory.rs:14-15`
- **Impact**: Low
- **Detail**: Vectors and metadata are in separate DashMaps, requiring two lookups and two lock acquisitions per `get()`. Combining them into a single map with a struct value would halve the overhead.
- **Recommendation**: Combine into `DashMap<String, StoredEntry>` where `StoredEntry` contains both vector and metadata.

---

### 5. WASM Performance — Serialization and Memory Copying

#### Finding P-14: `Float32Array::to_vec()` copies data across WASM boundary

- **Location**: `crates/ruvector-wasm/src/lib.rs:120`, `crates/ruvector-wasm/src/lib.rs:317`
- **Impact**: High
- **Detail**: Every `insert` and `search` call copies the entire vector from JS to Rust via `Float32Array::to_vec()`. For high-dimensional vectors (e.g., 1536d), this is 6KB of copying per operation. The WASM linear memory could be accessed directly via `Float32Array::view()` to get a zero-copy slice.
- **Recommendation**: Use `Float32Array::view()` (unsafe but zero-copy) for read-only operations like search. For insert, the copy is necessary since the data needs to persist, but could use `copy_from` on a pre-allocated buffer.

#### Finding P-15: serde_wasm_bindgen serialization for metadata in every getter

- **Location**: `crates/ruvector-wasm/src/lib.rs:152-153`
- **Impact**: Medium
- **Detail**: The `metadata` getter on `JsVectorEntry` and `JsSearchResult` serializes via `to_value()` on every access, creating new JS objects each time.
- **Recommendation**: Cache the serialized JsValue or use lazy conversion.

#### Finding P-16: Benchmark function uses `js_sys::Math::random()` in hot loop

- **Location**: `crates/ruvector-wasm/src/lib.rs:468-469`
- **Impact**: Low
- **Detail**: The `benchmark` function calls `js_sys::Math::random()` per element, which crosses the WASM-JS boundary for each random number. For a 1000-dimension vector, that is 1000 JS interop calls per vector.
- **Recommendation**: Use a Rust PRNG (e.g., `rand::rngs::SmallRng`) seeded once from JS.

---

### 6. NAPI-RS Performance — JS-Rust Data Conversion

#### Finding P-17: `self.vector.to_vec()` in JsVectorEntry::to_core()

- **Location**: `crates/ruvector-node/src/lib.rs:155`
- **Impact**: High
- **Detail**: Every `insert` from Node.js copies the Float32Array into a new Rust `Vec<f32>`. For batch inserts of high-dimensional vectors, this is significant. NAPI-RS supports borrowing the buffer directly via `Float32Array::as_ref()`.
- **Recommendation**: Use `Float32Array` buffer borrowing where possible to avoid copies.

#### Finding P-18: `std::sync::RwLock` instead of `parking_lot::RwLock` in NAPI bindings

- **Location**: `crates/ruvector-node/src/lib.rs:224`
- **Impact**: Medium
- **Detail**: The VectorDB wrapper in the Node bindings uses `std::sync::RwLock`, while the core crate uses `parking_lot::RwLock`. `parking_lot` is faster (no OS syscall overhead, no poisoning) and is already a dependency.
- **Recommendation**: Switch to `parking_lot::RwLock` for consistency and performance.

#### Finding P-19: Metadata JSON parsing on every insert

- **Location**: `crates/ruvector-node/src/lib.rs:149-151`
- **Impact**: Medium
- **Detail**: `JsVectorEntry::to_core()` calls `serde_json::from_str()` on the metadata JSON string for every insert. The caller already had a JS object that was stringified, so it is being serialized and deserialized redundantly.
- **Recommendation**: Accept metadata as a JsObject and convert directly to HashMap using NAPI-RS object APIs rather than going through JSON string intermediary.

---

### 7. Hot Paths — Critical Path Optimization

#### Finding P-20: FlatIndex search does full sort instead of partial sort

- **Location**: `crates/ruvector-core/src/index/flat.rs:64`
- **Impact**: Medium
- **Detail**: `FlatIndex::search` sorts all N results by distance and then truncates to k. For k << N (e.g., k=10, N=100000), this is O(N log N) when O(N + k log N) using a heap-based partial sort would suffice.
- **Recommendation**: Use a `BinaryHeap` of size k to maintain the top-k results during iteration, or use `select_nth_unstable_by` for partial sort.

#### Finding P-21: Attention computation does not use SIMD

- **Location**: `crates/ruvector-attention/src/attention/scaled_dot_product.rs:31-42`
- **Impact**: Medium
- **Detail**: The `compute_scores` method uses scalar iterator-based dot product. For large embedding dimensions (768, 1024), SIMD dot product from the core crate or `simd_intrinsics` module would be significantly faster.
- **Recommendation**: Reuse `crate::distance::dot_product_distance` or the SIMD dot product from `simd_intrinsics.rs`.

#### Finding P-22: `format!()` allocation in ID generation on insert

- **Location**: `crates/ruvector-core/src/storage_memory.rs:34`
- **Impact**: Low
- **Detail**: `generate_id()` uses `format!("vec_{}", id)` which allocates a String on every auto-generated insert. For high-throughput ingestion, this adds up.
- **Recommendation**: Use a pre-formatted buffer or switch to integer-based IDs internally.

#### Finding P-23: `par_bridge()` on DashMap iterator is suboptimal

- **Location**: `crates/ruvector-core/src/index/flat.rs:42`
- **Impact**: Medium
- **Detail**: `par_bridge()` wraps a sequential iterator into a parallel one, but it cannot split the work efficiently since DashMap's iterator is not random-access. This limits parallelism and can cause thread starvation.
- **Recommendation**: Collect DashMap entries into a Vec first, then use `par_iter()`, or use DashMap's `par_iter()` if available (via the `rayon` feature on DashMap).

#### Finding P-24: Forward push uses dense vectors for sparse problems

- **Location**: `crates/ruvector-solver/src/forward_push.rs:162-166`
- **Impact**: Medium
- **Detail**: `forward_push_core` allocates dense `Vec<f64>` of size n for `estimate`, `residual`, and `in_queue`. For sublinear PPR on graphs with millions of nodes where only O(1/epsilon) vertices are touched, a sparse HashMap-based approach would use far less memory.
- **Recommendation**: Use `HashMap<usize, f64>` for estimate and residual to achieve true sublinear memory usage for large graphs.

---

## Summary by Impact

| Impact   | Count | Findings                                            |
|----------|-------|-----------------------------------------------------|
| Critical | 1     | P-05                                                |
| High     | 5     | P-01, P-03, P-09, P-14, P-17                       |
| Medium   | 11    | P-02, P-04, P-07, P-08, P-11, P-12, P-15, P-18, P-19, P-20, P-21, P-23, P-24 |
| Low      | 4     | P-06, P-10, P-16, P-22                             |

## Top 3 Priorities

1. **P-05 (Critical)**: Fix O(n^2) HNSW deserialization — use a HashMap lookup instead of linear scan
2. **P-09 (High)**: Enable parallel HNSW batch insertion via `hnsw_rs::parallel_insert_data`
3. **P-03 (High)**: Make vector enrichment in search results opt-in to avoid unnecessary storage reads and allocations
