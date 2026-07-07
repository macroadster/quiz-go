# Problem 012: The Shared Counter — Solution

## Answer

**Correct: B)**

The `counter++` operation is not atomic — it consists of a read, increment, and write. When 1000 goroutines execute `counter++` concurrently without synchronization, multiple goroutines may read the same value of `counter` before any of them write back the incremented value, causing lost updates. This is a classic data race. The program compiles and runs (Go does not prevent data races at compile time), but the final value of `counter` will typically be less than 1000 and will vary between runs. Running with the race detector (`go run -race`) would report a data race. The fix is to use `sync.Mutex`, `sync/atomic.AddInt64`, or channel-based synchronization.

## Common LLM Mistakes

1. **Predicting deterministic output of 1000:** LLMs often fail to recognize data races in simple increment operations, assuming that `counter++` is atomic because it's a single statement. It is not — it compiles to multiple instructions.
2. **Predicting a panic:** While running with `-race` would cause the program to panic with a race report, running normally does not panic — it silently produces wrong results, which is arguably worse.
3. **Predicting a compile error:** Go does not prevent concurrent access to variables at compile time. The race detector is a runtime tool, not a compiler check.

## Key Concepts

- `counter++` is not an atomic operation (read-modify-write)
- Data races cause undefined behavior per Go's memory model
- Use `sync.Mutex`, `sync/atomic`, or channels to synchronize access
