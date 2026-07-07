# Problem 014: The Cancelled Worker — Solution

## Answer

**Correct: A)**

The worker goroutine runs an infinite loop with a `select` that either receives a cancellation signal from `ctx.Done()` or sends the next integer on the `results` channel. Main reads three values (1, 2, 3) from the results channel, then calls `cancel()`. The 50ms sleep gives the worker time to notice the cancellation. When `cancel()` is called, the context's `Done()` channel is closed, which makes the `<-ctx.Done()` case in the worker's select ready. On the next iteration of the worker's select loop, it will pick the `ctx.Done()` case (or it may already be blocked on `results <- i` and will not be selected, but since main is no longer reading from `results`, the send case blocks and the `Done` case becomes the only ready case on the next select evaluation). The worker prints "worker: cancelled" and returns, cleanly exiting. This is the standard context cancellation pattern in Go.

## Common LLM Mistakes

1. **Predicting a goroutine leak:** LLMs may think the worker never sees the cancellation because it's blocked trying to send on `results`. However, the select statement evaluates both cases, and once ctx is cancelled, the Done case will eventually be selected.
2. **Missing the sleep importance:** LLMs may predict the output omits "worker: cancelled" because main exits too quickly. The 50ms sleep ensures the worker has time to process the cancellation.
3. **Predicting immediate termination after cancel:** LLMs may not realize that cancel() only closes the Done channel — the worker must still select on it in its next loop iteration.

## Key Concepts

- `context.WithCancel` returns a cancel function that closes the context's Done channel
- `select` with `ctx.Done()` is the idiomatic pattern for cancellable goroutines
- Cancellation is cooperative — the goroutine must check for it
