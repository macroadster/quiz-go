# Problem 043: sync.Map vs Regular Map Under Concurrency — Solution

## Answer

**Correct: C)**

The program will crash with `fatal error: concurrent map writes`. Since Go 1.6, the Go runtime includes a lightweight concurrent map access detector. When multiple goroutines write to the same map concurrently without synchronization, the runtime detects this and intentionally crashes the program with a fatal error — this is not a panic and cannot be recovered. This detection happens regardless of whether the race detector (`-race`) is enabled. The runtime sets a flag when a goroutine begins writing to a map and checks this flag on every map access; if another goroutine attempts to read or write the map while the flag is set, the program is killed. This is distinct from the race detector: the map concurrent access detector is always active in the standard Go runtime and produces an unrecoverable fatal error, not just a warning.

## Common LLM Mistakes

1. **Treating it as a soft data race:** LLMs often say the program "has a data race" but will "usually work fine" without `-race`. This is wrong — Go's runtime actively detects concurrent map writes and fatally crashes the program even without the race detector enabled.
2. **Confusing fatal error with panic:** LLMs may say the program "panics." The concurrent map write detection produces a `fatal error` via `throw()`, which is NOT a panic and CANNOT be caught by `recover()`. This is an important distinction.
3. **Suggesting different-key access is safe:** LLMs sometimes reason that if goroutines write different keys, there's no conflict. Map operations in Go are not per-key — the entire map data structure is involved in every write due to potential hash table resizing and bucket manipulation.

## Key Concepts

- Go runtime detects concurrent map writes and issues an unrecoverable fatal error
- This detection is always active, not dependent on the `-race` flag
- Map concurrent access is per-map, not per-key — all keys share the same internal structure
