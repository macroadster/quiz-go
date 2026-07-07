# Problem 054: Mutex is Not Reentrant — Solution

## Answer

**Correct: B)**

The program prints `in a` then deadlocks. Function `a()` acquires the mutex with `mu.Lock()`, prints "in a", then calls `b()`. Function `b()` also tries to acquire the same mutex with `mu.Lock()`. Since `sync.Mutex` is not reentrant (also called non-recursive), the second `Lock` call blocks forever waiting for the mutex to be unlocked — but it will never be unlocked because the goroutine that holds it is the same one waiting to acquire it. This is a self-deadlock. Go's runtime deadlock detector will eventually detect that all goroutines are asleep and print `fatal error: all goroutines are asleep - deadlock!`. This is a deliberate design decision in Go: the `sync.Mutex` type does not track which goroutine owns it, so it has no way to know that the same goroutine is re-locking. The Go developers intentionally did not implement reentrant mutexes, as they consider them an anti-pattern that hides design problems.

## Common LLM Mistakes

1. **Assuming Go mutexes are reentrant:** LLMs familiar with Java's `synchronized` (which is reentrant) or C++'s `std::recursive_mutex` often assume Go's `sync.Mutex` behaves similarly. Go deliberately provides only non-reentrant mutexes. There is no `sync.RecursiveMutex` in the standard library.
2. **Expecting a panic with an error message:** LLMs may predict that Go detects the double-lock and panics with a descriptive error like "mutex already locked." Go's `sync.Mutex` has no ownership tracking — it does not know which goroutine holds the lock. The result is a silent deadlock, not an informative panic.
3. **Claiming `defer mu.Unlock()` runs before `b()` is called:** LLMs may misunderstand defer timing and think the unlock in `a()` runs before `b()` executes. Deferred functions run when the enclosing function returns, not when a nested function is called. The unlock in `a()` cannot run until `a()` itself returns, which requires `b()` to complete first.

## Key Concepts

- `sync.Mutex` is not reentrant — locking it twice from the same goroutine deadlocks
- Go mutexes have no goroutine ownership tracking
- Deferred functions run on function return, not before nested function calls
