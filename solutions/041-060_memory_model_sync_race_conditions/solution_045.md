# Problem 045: RWMutex Reader/Writer Semantics — Solution

## Answer

**Correct: C)**

The program deadlocks. When `writeData(42)` is called, it acquires the write lock via `mu.Lock()`. Inside `writeData`, it then calls `readData()`, which tries to acquire a read lock via `mu.RLock()`. However, `sync.RWMutex` is not reentrant — a goroutine that holds a write lock cannot acquire a read lock on the same `RWMutex`. The `RLock` call will block waiting for the write lock to be released, but the write lock will never be released because the goroutine holding it is now blocked on `RLock`. This creates a deadlock. Go's runtime deadlock detector will detect that all goroutines are asleep and print `fatal error: all goroutines are asleep - deadlock!`. This is a common pitfall when composing functions that each perform their own locking — nested locking on a non-reentrant mutex always deadlocks.

## Common LLM Mistakes

1. **Assuming RWMutex is reentrant:** LLMs often assume that a goroutine holding a write lock can also acquire a read lock, reasoning that "a writer should be able to read." In Go, `sync.RWMutex` is not reentrant in any form — neither `Lock` followed by `Lock`, nor `Lock` followed by `RLock`, nor `RLock` followed by `Lock` from the same goroutine will work.
2. **Predicting `wrote: 42`:** LLMs may reason that `readData` would see `data = 42` and return it. But `readData` never completes because it deadlocks on `RLock` before reading the value.
3. **Expecting a panic instead of deadlock:** LLMs may claim Go detects the recursive lock and panics with an error message. Go's mutex types do not track which goroutine holds them — there is no ownership check. The result is a silent deadlock, detected only by the runtime's all-goroutines-blocked detector.

## Key Concepts

- `sync.RWMutex` is not reentrant — a goroutine cannot re-acquire any lock it already holds
- Write-locked `RWMutex` blocks all subsequent `RLock` calls, including from the same goroutine
- Go mutexes have no concept of goroutine ownership
