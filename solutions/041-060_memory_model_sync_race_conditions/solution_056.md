# Problem 056: sync.Once Blocks Until Completion — Solution

## Answer

**Correct: B)**

All five goroutines print `ready`. The Go specification for `sync.Once` guarantees two properties: (1) the function passed to `Do` is executed exactly once, and (2) the return of `once.Do(f)` in any goroutine happens-after the completion (return) of `f`. This means that when the first goroutine calls `once.Do(setup)`, it begins executing `setup()`, which sleeps for 200ms and then sets `value = "ready"`. All other goroutines that call `once.Do(setup)` during this time will block — they do not skip or return early. They wait until the first caller's `setup()` function returns completely. After `setup` returns, all blocked `once.Do` calls return, and the happens-before guarantee ensures that all goroutines observe `value == "ready"`. The Go memory model explicitly states: "the return of `once.Do(f)` is synchronized after the return of the call to `f`," which means all memory writes within `f` are visible to all callers after `once.Do` returns.

## Common LLM Mistakes

1. **Assuming subsequent callers return immediately:** LLMs frequently state that `once.Do` returns immediately for the non-first callers, leading to them reading an empty `value`. This is wrong — `once.Do` blocks all callers until the first execution completes. It does not use a "fire and forget" model.
2. **Claiming only the first goroutine sees the value:** LLMs may reason that since only one goroutine runs `setup`, only that goroutine observes the write. The happens-before guarantee of `sync.Once` extends to ALL callers — it is a synchronization point, not just an execution guard.
3. **Predicting a data race on `value`:** LLMs may flag the access to `value` after `once.Do` as a data race. Since `once.Do` provides a happens-before guarantee, the write to `value` inside `setup` happens-before any read of `value` after `once.Do` returns in any goroutine. There is no data race.

## Key Concepts

- `sync.Once.Do` blocks all callers until the first caller's function completes
- Return of `once.Do(f)` happens-after `f` returns — this is a full happens-before guarantee
- `sync.Once` is a synchronization primitive, not just a "run once" flag
