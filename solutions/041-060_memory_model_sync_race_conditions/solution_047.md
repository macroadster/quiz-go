# Problem 047: sync.Pool GC Behavior — Solution

## Answer

**Correct: B)**

The program prints `before GC: cached` then `after GC: new`. The first `Get` retrieves `"cached"` because it was placed in the pool by `Put` and no GC has occurred. After putting `"cached2"` into the pool and then calling `runtime.GC()`, the garbage collector is permitted to clear all objects from the pool. The `sync.Pool` documentation explicitly states: "Any item stored in the Pool may be removed automatically at any time without notification. If the Pool holds the only reference when this happens, the item might be deallocated." In practice, the Go runtime clears pools during every garbage collection cycle (specifically during the STW phase). Therefore, the second `Get` finds the pool empty and calls the `New` function, which returns `"new"`. This behavior is by design — `sync.Pool` is intended as a short-lived cache for reducing allocation pressure, not as a persistent store.

## Common LLM Mistakes

1. **Assuming pool values persist across GC:** LLMs often treat `sync.Pool` like a concurrent map or cache, expecting put values to remain indefinitely. The fundamental design of `sync.Pool` is that the GC can clear it at any time, making it unsuitable for storing values that must persist.
2. **Claiming GC only collects unreachable objects:** LLMs reason that since `pool` is still reachable, its contents should survive GC. Pool clearing is a special runtime behavior — the pool itself is reachable, but the runtime explicitly empties its contents during GC, separate from normal reachability-based collection.
3. **Predicting `before GC: new`:** LLMs sometimes claim `Put` does not actually store the value, or that `Get` always calls `New`. `Put` does store the value and `Get` returns it before calling `New` — but only until the next GC cycle.

## Key Concepts

- `sync.Pool` contents are cleared by the garbage collector at each GC cycle
- Pool is designed for temporary object reuse, not persistent storage
- `New` function is called only when `Get` finds no available object in the pool
