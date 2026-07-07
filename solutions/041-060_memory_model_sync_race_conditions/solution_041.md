# Problem 041: Data Race on Shared Counter — Solution

## Answer

**Correct: C)**

The program contains a data race on the `counter` variable. Multiple goroutines read and write `counter` concurrently via the `counter++` operation (which is actually a read-modify-write sequence: load, increment, store) without any synchronization. Per the Go memory model, a data race exists when two goroutines access the same variable concurrently and at least one of the accesses is a write. Programs with data races have undefined behavior. In practice, the unsynchronized increments will result in lost updates because multiple goroutines can read the same value, increment it, and write back the same result, leading to a final count that is some unpredictable value less than or equal to 1000. The value will vary across runs depending on goroutine scheduling and CPU timing.

## Common LLM Mistakes

1. **Assuming atomicity of `++`:** LLMs often treat `counter++` as an atomic operation. In Go, `++` is a statement that compiles to separate load, add, and store instructions — not an atomic read-modify-write. Without synchronization, concurrent increments are a data race.
2. **Predicting a deterministic result:** LLMs sometimes claim the result will "usually be close to 1000" or give a specific number. With undefined behavior, no prediction is valid — the compiler and hardware are free to produce any outcome.
3. **Expecting a panic or crash:** LLMs may claim Go detects concurrent integer writes at runtime. Unlike concurrent map access, the Go runtime does NOT detect data races on plain variables at runtime (only the race detector tool does). The program runs but produces incorrect results silently.

## Key Concepts

- `counter++` is not atomic — it is a read-modify-write sequence
- Data races on plain variables produce undefined behavior per the Go memory model
- Go runtime does not detect data races on plain variables (only `-race` flag does)
