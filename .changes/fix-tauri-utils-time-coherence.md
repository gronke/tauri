---
"tauri-utils": "patch:bug"
---

Fixed `tauri-utils` failing to compile (`error[E0119]: conflicting implementations`) when `time >= 0.3.47` is resolved (pulled in transitively via `plist`). `time` implements traits on an associated-type projection, which coherence cannot prove disjoint from a local type, so the compiler rejected the blanket `impl<T: Into<Number>> From<T> for Value` and `impl<P: AsRef<Path>> From<P> for AssetKey`. Both are now concrete `From` impls over the types they previously covered (`i64`/`f64`/`Number` and the common path-like types), which removes the overlap while keeping every existing call site working.
