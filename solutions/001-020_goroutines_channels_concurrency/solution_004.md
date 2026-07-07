# Problem 004: The Closed Channel's Gift — Solution

## Answer

**Correct: A)**

After sending two values (10 and 20) to the buffered channel and closing it, the channel has two values in its buffer. The first two receives retrieve `10` and `20` with `ok=true`, indicating successful receives of actual sent values. After the buffer is drained, subsequent receives on the closed channel immediately return the zero value for the element type (`0` for `int`) with `ok=false`, indicating no more values will ever be sent. This is the fundamental contract of closed channels in Go: they first yield all buffered values, then yield zero values indefinitely. The channel never deadlocks because receiving from a closed channel never blocks.

## Common LLM Mistakes

1. **Predicting a panic after buffer drains:** LLMs sometimes think receiving from a closed, empty channel panics. It does not — it returns the zero value with `ok=false` immediately and indefinitely.
2. **Predicting a deadlock:** LLMs may think the third or fourth receive blocks forever, but receives on closed channels never block, even when the buffer is empty.
3. **Confusing ok values:** LLMs sometimes predict `ok=true` for all receives or `ok=false` for all receives, failing to distinguish between buffered values (ok=true) and post-close zero values (ok=false).

## Key Concepts

- Closed channels return buffered values first (with ok=true), then zero values (with ok=false)
- Receiving from a closed channel never blocks
- The comma-ok pattern is the idiomatic way to distinguish real values from zero values on closed channels
