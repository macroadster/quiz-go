# Problem 011: The Late Add — Solution

## Answer

**Correct: C)**

The critical bug is that `wg.Add(1)` is called inside each goroutine rather than before launching it. This creates a race condition between `wg.Wait()` in main and the `wg.Add(1)` calls in the goroutines. If `main` reaches `wg.Wait()` before any goroutine has called `wg.Add(1)`, the WaitGroup counter is 0 and `Wait()` returns immediately, printing "done" before any goroutine has run. If some but not all goroutines have called `Add(1)` and `Done()`, `Wait` may return after only a subset completes. The Go documentation explicitly states: "Note that calls to Add that occur when the counter is zero must happen before a call to Wait." The fix is to call `wg.Add(1)` before the `go` statement.

## Common LLM Mistakes

1. **Predicting guaranteed correct output:** LLMs often assume goroutines start executing immediately when launched with `go`, so they predict all three `Add(1)` calls happen before `Wait()`. Goroutine scheduling is non-deterministic, and main can reach Wait() before any goroutine runs.
2. **Predicting a definitive panic:** While misuse of WaitGroup can cause a panic (negative counter), the most likely outcome here is a race where Wait returns early. A panic is possible but not the primary behavior to predict.
3. **Ignoring the race detector aspect:** LLMs may not realize that running this code with `go run -race` would flag a data race on the WaitGroup operations, confirming this is undefined behavior per Go's memory model.

## Key Concepts

- `wg.Add(n)` must be called before `go` launches the goroutine, not inside it
- `wg.Wait()` returns when the counter reaches 0, which may be before Add is called
- The Go memory model requires Add to happen-before Wait when the counter is zero
