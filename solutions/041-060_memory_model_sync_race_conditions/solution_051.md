# Problem 051: sync.Cond Signal vs Broadcast — Solution

## Answer

**Correct: B)**

Only one worker will print "proceeding." `cond.Signal()` wakes exactly one goroutine waiting on the condition variable. That goroutine re-acquires the mutex, checks `ready == true`, exits the `for` loop, prints its message, and unlocks the mutex. However, the other two goroutines remain blocked inside `cond.Wait()` — they never wake up because `Signal` was called only once. Even though `ready` is now `true`, the remaining goroutines will never recheck the condition because they are asleep in `Wait` and no subsequent `Signal` or `Broadcast` is issued. `cond.Wait` does not periodically poll the condition — it blocks until explicitly woken by `Signal` or `Broadcast`. The critical distinction from option C is subtle: `Wait` atomically releases the mutex and suspends the goroutine; it does not re-acquire the mutex and recheck the condition when some other goroutine releases the mutex. Only an explicit `Signal` or `Broadcast` call wakes waiting goroutines. After 500ms, the program exits with two goroutines still blocked.

## Common LLM Mistakes

1. **Confusing Signal with Broadcast:** LLMs often assume `Signal` wakes all waiters or that woken goroutines somehow cascade and wake others. `Signal` wakes exactly one goroutine. To wake all, `Broadcast` must be used. There is no "chain reaction" where one goroutine unlocking the mutex wakes the next waiter.
2. **Assuming mutex unlock wakes `Wait`ers:** LLMs may reason that when the woken goroutine calls `mu.Unlock()`, other goroutines blocked in `Wait` will reacquire the mutex and proceed. This confuses `Wait` with a simple `mu.Lock()`. `cond.Wait()` suspends on the condition variable's wait queue, not on the mutex. Only `Signal` or `Broadcast` moves goroutines from the wait queue to the ready queue.
3. **Claiming all 3 proceed because `ready` is `true`:** LLMs may note that `ready` is `true` and the `for !ready` loop should exit. But the remaining goroutines are suspended inside `cond.Wait()` and will never re-evaluate the loop condition without being woken up first.

## Key Concepts

- `Signal` wakes exactly one waiting goroutine; `Broadcast` wakes all
- `cond.Wait()` suspends on the condition variable's internal queue, not on the mutex
- Goroutines in `Wait` do not wake when the mutex is released — only `Signal`/`Broadcast` wakes them
