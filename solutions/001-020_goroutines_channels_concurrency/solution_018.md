# Problem 018: Close as Broadcast — Solution

## Answer

**Correct: C)**

Closing a channel unblocks all goroutines currently waiting to receive from it. Each receive on a closed channel immediately returns the zero value (in this case, `struct{}{}` for `chan struct{}`). This is the "close as broadcast" pattern in Go — instead of sending N values to wake up N goroutines, you close the channel once and all receivers wake up simultaneously. All five goroutines are blocked on `<-quit`. When `close(quit)` is called, all five receives complete, each goroutine prints its ID and calls `wg.Done()`. The WaitGroup then reaches zero and `wg.Wait()` returns, printing "all done." The IDs 0-4 will all appear but in non-deterministic order since the goroutines run concurrently after being unblocked.

## Common LLM Mistakes

1. **Thinking only one goroutine is unblocked:** LLMs may confuse `close` with sending a single value. Sending would unblock only one receiver; closing unblocks all receivers. This is the fundamental distinction that makes close useful as a broadcast.
2. **Predicting a panic:** LLMs may think closing a channel while goroutines are blocked receiving from it causes a panic. It does not — closing is safe regardless of waiting receivers. Only sending to a closed channel panics.
3. **Not understanding struct{} channels:** LLMs may be confused by `chan struct{}` and think it cannot carry useful signals. The empty struct channel is idiomatic Go for pure signaling without data.

## Key Concepts

- Closing a channel unblocks all receivers simultaneously (broadcast semantics)
- `chan struct{}` is the idiomatic signal-only channel type (zero memory per element)
- Close is safe with blocked receivers; only sending to a closed channel panics
