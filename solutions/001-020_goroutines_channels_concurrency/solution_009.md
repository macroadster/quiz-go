# Problem 009: The One-Way Street — Solution

## Answer

**Correct: C)**

Go allows implicit conversion from a bidirectional channel (`chan int`) to either a send-only (`chan<- int`) or receive-only (`<-chan int`) channel. When `ch` (type `chan int`) is passed to `produce`, it is implicitly converted to `chan<- int`. Within `produce`, the function can send and close the channel — closing a send-only channel is permitted because the Go specification states that `close` is a send-side operation (the built-in function `close(c)` requires `c`'s type to be a bidirectional channel or a send-only channel). The `consume` function receives the same `chan int` implicitly converted to `<-chan int`, and `range` works correctly on receive-only channels. The program prints 42 and exits cleanly.

## Common LLM Mistakes

1. **Thinking close(ch) fails on chan<-:** LLMs commonly believe you cannot close a send-only channel, but the Go spec explicitly permits it. Only receive-only channels cannot be closed.
2. **Thinking implicit conversion fails:** LLMs may predict a compile error, not realizing that bidirectional-to-directional channel conversion is implicit in Go and doesn't require a type assertion.
3. **Confusing the direction arrows:** LLMs sometimes confuse `chan<- int` (send-only) with `<-chan int` (receive-only), leading them to predict the wrong compile error.

## Key Concepts

- `chan T` implicitly converts to `chan<- T` (send-only) and `<-chan T` (receive-only)
- `close()` is allowed on `chan T` and `chan<- T` but not on `<-chan T`
- Directional channels enforce communication discipline at compile time
