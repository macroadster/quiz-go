# Problem 013: The Channel Relay — Solution

## Answer

**Correct: B)**

This code uses the "channel of channels" pattern for request-reply communication. The goroutine creates a reply channel (buffered with capacity 1), sends it through the `req` channel, then prints "sent reply channel." Meanwhile, main receives the reply channel from `req`, sends `99` into it (which succeeds because the reply channel is buffered), then receives `99` back from the reply channel and prints "got: 99." The ordering is deterministic: the goroutine's `req <- reply` synchronizes with main's `replyCh := <-req`, so the goroutine's print happens first (or concurrently with main's subsequent operations). The goroutine prints "sent reply channel" after its send on `req` completes, and main prints "got: 99" after receiving from the reply channel. Since the goroutine's send on the unbuffered `req` channel synchronizes with main's receive, "sent reply channel" is printed before or concurrently with "got: 99."

## Common LLM Mistakes

1. **Predicting a deadlock:** LLMs sometimes think sending a channel through another channel creates a circular dependency. The pattern is actually straightforward: the goroutine sends the reply channel, main receives it and uses it.
2. **Predicting a compile error:** LLMs may incorrectly believe that channels cannot carry other channels as values. In Go, channels are first-class values and `chan chan int` is perfectly valid.
3. **Getting the print order wrong:** LLMs may predict "got: 99" first, not realizing that the unbuffered `req` channel synchronizes the goroutine and main at the handoff point.

## Key Concepts

- Channels are first-class values in Go and can be sent through other channels
- `chan chan int` is a valid type for request-reply patterns
- Unbuffered channel sends provide happens-before synchronization
