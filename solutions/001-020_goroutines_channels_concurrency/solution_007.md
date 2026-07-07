# Problem 007: The Impatient Select — Solution

## Answer

**Correct: B)**

The `default` case in a `select` statement is chosen when no other case is immediately ready. The goroutine that sends "hello" on `ch` first sleeps for 100 milliseconds, so at the instant the `select` evaluates, no value is available on the unbuffered channel `ch`. Since the channel receive case is not ready, the `default` case executes immediately, printing "no message." The program then exits, and the goroutine sleeping in the background is terminated when the process ends. The `default` case makes `select` non-blocking — without it, the select would block until the goroutine sends the value. This pattern is commonly used for try-receive and try-send operations in Go.

## Common LLM Mistakes

1. **Ignoring the timing:** LLMs sometimes assume the goroutine has already sent its value by the time select runs, predicting "hello." In reality, the goroutine sleeps for 100ms, which is an eternity compared to the time it takes main to reach the select.
2. **Predicting non-deterministic behavior:** LLMs may say the output depends on scheduling. While technically goroutine scheduling isn't guaranteed, the 100ms sleep makes it virtually certain that default wins.
3. **Forgetting that default makes select non-blocking:** LLMs may predict a deadlock, not realizing that default prevents blocking even when all channel cases would block.

## Key Concepts

- The `default` case makes `select` non-blocking
- If no channel operation is immediately ready, `default` executes
- A `select` without `default` blocks until at least one case is ready
