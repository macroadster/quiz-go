# Problem 015: The Forgotten Receiver — Solution

## Answer

**Correct: B)**

The `leakyQuery` function spawns three goroutines, each sending to the same unbuffered channel `ch`. Only one send can be received (the `return <-ch` line receives exactly one value). The other two goroutines remain blocked forever trying to send on the unbuffered channel because no one will ever receive from `ch` again — the channel is local to `leakyQuery` and goes out of scope, but the blocked goroutines prevent it from being garbage collected. The result will be one of 5, 10, or 15 depending on which goroutine's send is received first. After the 100ms sleep, `runtime.NumGoroutine()` returns 3: the main goroutine plus the two leaked goroutines still blocked on send. This is a goroutine leak — a common bug in Go programs where spawned goroutines block on channel operations that will never complete.

## Common LLM Mistakes

1. **Predicting Goroutines: 1:** LLMs often assume blocked goroutines are garbage collected when the channel goes out of scope. They are not — a goroutine blocked on a channel send keeps both the goroutine and the channel alive.
2. **Predicting a fixed result of 5:** LLMs may assume goroutines execute in launch order. The result is whichever goroutine happens to send first, which is non-deterministic.
3. **Predicting a deadlock:** LLMs may think all three goroutines sending to an unbuffered channel causes a deadlock. It does not — main receives one value, leaving only the other two blocked (not all goroutines, since main continues).

## Key Concepts

- Goroutines blocked on channel operations are not garbage collected
- Unbuffered channels require matching send-receive pairs; unmatched senders block forever
- Goroutine leaks are a common source of memory leaks in Go
