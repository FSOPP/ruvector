# Security Review: ruvector Codebase

**Date**: 2026-02-28
**Reviewer**: security-reviewer (automated agent)
**Scope**: Full codebase

## Summary

The ruvector codebase is a large Rust project with 90+ crates including core vector operations, WASM bindings, NAPI-RS Node.js bindings, a PostgreSQL extension, FFI layers, and LLM inference. Reviewed 166 files containing `unsafe` code, all FFI boundaries, static mutable state, raw pointer operations, and credential handling.

---

## Findings

### Finding S-01: Unsound `SolverArena` — Use-After-Free via Aliased Mutable References

- **Location**: `crates/ruvector-solver/src/arena.rs:59-121`
- **Severity**: Critical
- **Description**: `SolverArena::alloc_slice()` returns `&mut [T]` with lifetime tied to `&self`, but the underlying `Vec<u8>` backing buffer can be reallocated by subsequent calls to `alloc_slice()` (line 81: `buf.resize(new_cap, 0)`). This invalidates all previously returned slice references, creating dangling pointers. The SAFETY comment at line 111 acknowledges this ("the previous reference is no longer used by the caller in safe solver patterns") but this is not enforced by the type system — the function is `pub` and callers can trivially trigger UB.
- **Recommendation**: Either (a) return indices instead of references, (b) use a `bumpalo`-style arena that never reallocates existing pages, or (c) mark `alloc_slice` as `unsafe` with documented invariants.

### Finding S-02: Pervasive `static mut` in WASM Modules — Data Races

- **Location**: `crates/micro-hnsw-wasm/src/lib.rs:90-139` (20+ `static mut` declarations), `crates/ruvector-temporal-tensor/src/ffi.rs:13`, `crates/ruvector-temporal-tensor/src/store_ffi.rs:200`, `crates/rvf/rvf-wasm/src/store.rs:390`, `crates/rvf/rvf-wasm/src/topk.rs:18-24`, `crates/cognitum-gate-kernel/src/lib.rs:70-71,443`, `crates/ruvector-mincut/src/wasm/agentic.rs:90`, `crates/rvf/rvf-solver-wasm/src/lib.rs:114`, `crates/ruvector-postgres/src/dag/guc.rs:6-11`
- **Severity**: High
- **Description**: Massive use of `static mut` throughout WASM and FFI modules. While WASM is single-threaded today, `static mut` is being deprecated in Rust and accessing it is always `unsafe`. The pattern in `micro-hnsw-wasm` has 20+ `static mut` globals with no synchronization. In the postgres module (`dag/guc.rs`), `static mut` strings and bools are used for GUC configuration — PostgreSQL extensions run in a multi-process environment where shared memory can be accessed concurrently.
- **Recommendation**: Replace `static mut` with `std::cell::Cell`/`RefCell` for single-threaded WASM contexts, or `std::sync::OnceLock`/`Mutex` for multi-threaded contexts. For postgres GUC values, use pgrx's GUC facilities.

### Finding S-03: Integer Overflow in WASM Kernel Size Calculations

- **Location**: `crates/ruvector-wasm/kernels/swiglu.rs:119`, `crates/ruvector-wasm/kernels/rmsnorm.rs:102-103`, `crates/ruvector-wasm/kernels/rope.rs:117-119`
- **Severity**: High
- **Description**: The WASM kernels compute `total_elements = (params.num_elements * params.hidden_dim) as usize` using wrapping u32 multiplication without overflow checks. If `num_elements * hidden_dim > u32::MAX`, the multiplication wraps, producing a smaller-than-expected value. The loop then iterates over fewer elements than the actual buffer size, or the pointers computed via `ptr.add(i)` can read/write out-of-bounds memory. Same pattern applies to `rmsnorm` and `rope` kernels.
- **Recommendation**: Use `checked_mul()` and return an error code on overflow, or validate that `num_elements * hidden_dim * sizeof(f32) <= input_size`.

### Finding S-04: Raw Pointer Dereference Without Null Check in WASM Kernels

- **Location**: `crates/ruvector-wasm/kernels/swiglu.rs:97`, `crates/ruvector-wasm/kernels/rmsnorm.rs:84`, `crates/ruvector-wasm/kernels/rope.rs:91`
- **Severity**: Medium
- **Description**: `kernel_forward` and `kernel_backward` functions dereference `desc_ptr` as `unsafe { &*desc_ptr }` without first checking for null. While WASM linear memory makes null-pointer dereference less catastrophic than on native, it still reads from address 0 which could produce garbage data leading to incorrect computation.
- **Recommendation**: Add `if desc_ptr.is_null() { return INVALID_INPUT; }` before the dereference (as done correctly in `kernel_info` at line 212).

### Finding S-05: `unwrap()` in Deallocation FFI Path — Potential Panic Across FFI Boundary

- **Location**: `crates/ruvector-fpga-transformer/src/ffi/c_abi.rs:246,254`
- **Severity**: Medium
- **Description**: In `fpga_result_free()`, `Layout::array::<i16>(r.logits_len).unwrap()` and `Layout::array::<u32>(r.topk_len * 2).unwrap()` can panic if the stored length values are corrupted or manipulated. Panicking across an FFI boundary is undefined behavior in Rust. The WASM targets with `panic = "abort"` mitigate this, but the FFI C ABI targets do not necessarily abort on panic.
- **Recommendation**: Replace `unwrap()` with `match` or `if let Ok(layout) = ...` and silently skip deallocation on invalid layout (or log the error).

### Finding S-06: `static mut` with `unwrap()` in FFI — Panic on Uninitialized Store

- **Location**: `crates/ruvector-temporal-tensor/src/ffi.rs:28`
- **Severity**: Medium
- **Description**: `with_store` calls `STORE.as_mut().unwrap()` which will panic if `store_init()` fails (theoretically impossible with current implementation, but fragile). More importantly, calling `store_init()` followed by `STORE.as_mut().unwrap()` is a TOCTOU pattern — safe only because WASM is single-threaded. If this code is ever compiled for a multi-threaded target, it's UB.
- **Recommendation**: Use `OnceLock` or `LazyLock` instead.

### Finding S-07: Missing Alignment Validation in `from_raw_parts` Calls

- **Location**: `crates/ruvector-gnn/src/mmap.rs:250-251`, `crates/ruvector-postgres/src/types/vector.rs:228-231`, `crates/ruvector-mincut-gated-transformer/src/state.rs:239-321` (multiple sites)
- **Severity**: Medium
- **Description**: Multiple `from_raw_parts` calls cast `*const u8` to `*const f32` or `*mut i8` without verifying alignment. While the mmap module does bounds checking, it does not assert that the offset is 4-byte aligned for f32. The postgres vector type similarly casts without alignment checks. Misaligned reads are UB on some architectures and cause performance penalties on others.
- **Recommendation**: Assert alignment before casting: `assert!(ptr as usize % std::mem::align_of::<f32>() == 0)` or use `read_unaligned`.

### Finding S-08: `mem::transmute` for SIMD Type Conversion

- **Location**: `crates/ruvector-core/src/simd_intrinsics.rs:107,177,834,933-935,1161,1203`, `crates/ruvector-delta-wasm/src/simd.rs:137,170`, `crates/ruvector-graph/src/executor/operators.rs:207`
- **Severity**: Low
- **Description**: SIMD code uses `std::mem::transmute` to convert between SIMD vector types and arrays (e.g., `__m256 -> [f32; 8]`). While this is a common pattern and technically sound for these specific type pairs, `transmute` is maximally unsafe and bypasses all type checking. If SIMD types change size across compiler versions, this silently produces UB.
- **Recommendation**: Prefer `std::arch` intrinsics like `_mm256_storeu_ps` to extract values from SIMD registers, or use `to_array()` where available.

### Finding S-09: Clippy Warnings Globally Suppressed in Security-Critical Code

- **Location**: `crates/ruvector-postgres/src/lib.rs:13`, `crates/cognitum-gate-kernel/src/lib.rs:54`
- **Severity**: Medium
- **Description**: The PostgreSQL extension suppresses ALL clippy warnings with `#![allow(clippy::all)]`. This is the most security-critical crate (runs inside PostgreSQL) and should have the strictest linting. Similarly, `cognitum-gate-kernel` suppresses `missing_safety_doc`. Only `prime-radiant` has `#![deny(unsafe_code)]`.
- **Recommendation**: Remove the blanket `clippy::all` allow in ruvector-postgres. Add `#![deny(unsafe_code)]` to all crates that don't need unsafe, and `#![warn(clippy::undocumented_unsafe_blocks)]` to crates that do.

### Finding S-10: Memory Leak Path in `ttc_alloc` / `ttc_dealloc`

- **Location**: `crates/ruvector-temporal-tensor/src/ffi.rs:229-250`
- **Severity**: Low
- **Description**: `ttc_alloc` uses `Vec::with_capacity` + `mem::forget` to allocate, and `ttc_dealloc` reconstructs the Vec with `from_raw_parts(ptr, 0, cap)`. If `ttc_dealloc` is called with a different `cap` than what was passed to `ttc_alloc`, or if `ptr` was not allocated by `ttc_alloc`, this is UB. The API does not validate that `ptr` is a valid allocation.
- **Recommendation**: Document the contract clearly. Consider storing the capacity alongside the pointer, or using `std::alloc::alloc/dealloc` with a `Layout` instead of Vec round-tripping.

### Finding S-11: No Hardcoded Secrets Found

- **Location**: N/A
- **Severity**: Info
- **Description**: Grep for hardcoded secrets, API keys, tokens, and passwords found no real credentials in the crate source. References to "secret" are in cryptographic contexts (Diffie-Hellman, signing) where they refer to legitimate key material. The `.env` file does not exist in the repo (only `.env.example`). The `CLAUDE.md` correctly documents that credentials live in `.env` and `~/.cargo/credentials.toml`.
- **Recommendation**: No action needed. Continue to ensure `.env` stays in `.gitignore`.

### Finding S-12: `ruvector-core::Arena` — Dangling Pointer Risk in `ArenaVec`

- **Location**: `crates/ruvector-core/src/arena.rs:50-62,201,210`
- **Severity**: High
- **Description**: `Arena::alloc_vec` returns `ArenaVec<T>` containing a raw pointer. `ArenaVec::as_slice()` and `as_slice_mut()` (lines 201, 210) use `from_raw_parts` on `self.ptr`. If the underlying `Arena` chunk is dropped or the arena is reset, these pointers become dangling. The lifetime is not tied to the arena's lifetime — `ArenaVec` can outlive its allocator.
- **Recommendation**: Tie `ArenaVec`'s lifetime to the `Arena` via a lifetime parameter: `ArenaVec<'a, T>`.

---

## Summary by Severity

| Severity | Count |
|----------|-------|
| Critical | 1     |
| High     | 3     |
| Medium   | 5     |
| Low      | 2     |
| Info     | 1     |

## Key Recommendations

1. **Audit all arena allocators** — Both `ruvector-solver::SolverArena` and `ruvector-core::Arena` have soundness issues with dangling references. Consider adopting a battle-tested crate like `bumpalo`.
2. **Eliminate `static mut`** — Replace all 30+ `static mut` declarations with safe alternatives (`Cell`, `RefCell`, `OnceLock`).
3. **Add overflow checks** to WASM kernel size computations.
4. **Remove `#![allow(clippy::all)]`** from the postgres extension and add `#![deny(unsafe_code)]` to crates that don't need unsafe.
5. **Add null-pointer checks** before all raw pointer dereferences in FFI entry points.
6. **Run `cargo audit`** periodically to check for known vulnerable dependencies.
