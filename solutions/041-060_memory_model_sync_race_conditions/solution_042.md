# Problem 042: Mutex Lock/Unlock Ordering with Defer — Solution

## Answer

**Correct: A)**

The program correctly prints `200`. Both `incrementAndGet` and `incrementExplicit` are properly synchronized. In `incrementAndGet`, `defer mu.Unlock()` runs when the function returns — but crucially, the return value of `count` is evaluated *before* the deferred `Unlock` executes. Go evaluates the return expression, copies the result to the return value location, and *then* runs deferred functions. So the sequence is: lock → increment → evaluate return value → unlock. In `incrementExplicit`, the unlock happens explicitly after capturing `result := count`. Both approaches correctly protect the increment operation with the mutex. Since all 200 goroutines properly serialize their access to `count`, no increments are lost, and the final value is exactly `200`. The two functions are never called from the same goroutine simultaneously, and they use the same mutex, so there is no conflict between deferred and explicit unlock patterns.

## Common LLM Mistakes

1. **Misunderstanding defer timing with return values:** LLMs frequently claim that `defer mu.Unlock()` releases the lock before the return value is captured, believing the returned `count` could be read after unlock. In Go, return values are evaluated before deferred functions run. The actual order is: evaluate return expression → assign to return slot → run deferred calls → return to caller.
2. **Claiming mixing defer/explicit unlock is problematic:** LLMs may assert that using both patterns on the same mutex across different functions causes issues. This is false — `Lock` and `Unlock` are independent calls, and whether they are deferred or explicit is a per-function choice with no cross-function interaction.
3. **Predicting a value less than 200:** LLMs may reason that some race exists between the two approaches and predict lost updates. Both functions hold the mutex for the entire critical section, so serialization is correct.

## Key Concepts

- Deferred functions run after the return expression is evaluated
- `defer mu.Unlock()` is safe and idiomatic — it does not release the lock prematurely
- Mixing deferred and explicit unlock across different functions sharing the same mutex is valid
