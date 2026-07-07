# Problem 008: The Never-Ending Range — Solution

## Answer

**Correct: D)**

The three values (1, 2, 3) are buffered in the channel. The goroutine starts and uses `range ch` to read from the channel, which will yield the three buffered values. After printing "1 2 3 ", the `range` loop blocks waiting for the next value because the channel has not been closed — `range` over a channel continues until the channel is closed. Meanwhile, `main` is blocked on `select {}` (an empty select blocks forever). At this point, both goroutines (main and the spawned one) are blocked. The Go runtime detects that all goroutines are asleep and triggers a fatal deadlock error. The key insight is that `range` over a channel requires the sender to close the channel to signal completion; without `close(ch)`, the range loop blocks indefinitely after draining the buffer.

## Common LLM Mistakes

1. **Predicting "1 2 3 done":** LLMs often assume range over a channel terminates when the buffer is empty. It does not — it terminates only when the channel is closed.
2. **Predicting immediate deadlock:** LLMs may think the deadlock occurs before any values are read. The three buffered values are successfully read first, then the deadlock occurs.
3. **Missing the role of select{}:** LLMs may not realize that `select {}` is a deliberate infinite block and may think the main goroutine exits normally, which would kill the spawned goroutine before it prints.

## Key Concepts

- `range` over a channel iterates until the channel is closed
- An unclosed channel causes `range` to block forever after the buffer is drained
- `select {}` blocks the current goroutine indefinitely
