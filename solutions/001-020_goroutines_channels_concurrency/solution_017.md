# Problem 017: The Blocking Once — Solution

## Answer

**Correct: D)**

`sync.Once` guarantees that the function passed to `Do` is executed exactly once, but it also guarantees that all concurrent callers of `Do` block until the one executing function returns. The first goroutine calls `once.Do(f1)` where `f1` sleeps for 200ms then prints "first". The second goroutine starts 50ms later and calls `once.Do(f2)`. Since the first `Do` is still executing (sleeping), the second goroutine's `Do` call blocks — it does not execute `f2`, and it does not return until `f1` completes. After 200ms, `f1` finishes and prints "first". Then the second goroutine's `Do` returns (without executing its function), and it proceeds to print "after once." The Go documentation states: "If once.Do(f) is called multiple times, only the first call will invoke f, even if f has a different value in each invocation. A new instance of Once is required for each function to execute."

## Common LLM Mistakes

1. **Predicting both functions execute:** LLMs may think each goroutine's `Do` runs its own function because they pass different functions. `sync.Once` guarantees exactly one function executes total, regardless of what functions later callers pass.
2. **Predicting the second goroutine doesn't block:** LLMs may think the second `Do` immediately returns (skipping its function) without waiting. `sync.Once` blocks all concurrent callers until the first function completes, ensuring the initialization is visible.
3. **Predicting "second" prints because the first hasn't completed:** LLMs may reason that since the first function is still sleeping, the "once" hasn't happened yet, so the second function should run. This misunderstands Once semantics — the first call "claims" the Once, and all other calls wait.

## Key Concepts

- `sync.Once.Do(f)` executes f exactly once, even with different f values in concurrent calls
- All concurrent callers of `Do` block until the executing function returns
- Once ensures the side effects of f are visible to all callers after Do returns
