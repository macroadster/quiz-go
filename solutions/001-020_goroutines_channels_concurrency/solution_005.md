# Problem 005: The Invisible Case — Solution

## Answer

**Correct: D)**

A nil channel (declared with `var ch1 chan int`) blocks forever on both send and receive operations. In a `select` statement, a case involving a nil channel is effectively disabled — it is never selected. The Go specification states that if a channel operand in a `select` case is nil, that case is skipped during evaluation. Since `ch1` is nil, only the `ch2` case is considered. Because `ch2` is a buffered channel with a value ready, the receive succeeds immediately and the program prints "ch2: 42". There is no panic — receiving from a nil channel outside of `select` would block forever, but inside `select` it is simply ignored. This nil-channel behavior is actually a useful pattern for dynamically enabling/disabling select cases at runtime.

## Common LLM Mistakes

1. **Predicting a panic:** LLMs often incorrectly state that receiving from a nil channel causes a panic. It blocks forever (outside select) or is skipped (inside select), but never panics.
2. **Predicting a deadlock:** LLMs sometimes think both cases are blocked because one channel is nil, forgetting that select evaluates each case independently and only needs one ready case.
3. **Predicting ch1: 0:** LLMs may think a nil channel receive returns the zero value immediately, confusing nil channel behavior with closed channel behavior.

## Key Concepts

- A nil channel blocks forever on send and receive operations
- In a `select`, cases with nil channels are skipped (never selected)
- Setting a channel to nil is an idiomatic way to disable a select case at runtime
