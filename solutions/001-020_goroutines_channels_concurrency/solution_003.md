# Problem 003: Writing to a Closed Door — Solution

## Answer

**Correct: B)**

The program first sends `1` to the buffered channel, then closes it. The receive `v, ok := <-ch` successfully retrieves the buffered value `1` with `ok` being `true`, because closed channels first drain their buffer before returning zero values. So "1 true" is printed. Then `ch <- 2` attempts to send on a closed channel, which per the Go specification causes a runtime panic: "send on closed channel." The "done" line is never reached. This is a fundamental rule in Go: closing a channel signals that no more values will be sent, and any subsequent send is a programming error that triggers a panic, not a compile-time error.

## Common LLM Mistakes

1. **Predicting a compile-time error:** LLMs sometimes think the compiler can detect sends on closed channels, but `close` is a runtime operation and the compiler cannot statically determine channel state.
2. **Getting the first receive wrong:** LLMs may incorrectly predict `0 false` for the first receive, not realizing that a closed buffered channel returns its buffered values before returning zero values.
3. **Thinking send on closed channel returns an error:** LLMs sometimes predict a graceful error or a no-op, not a panic. In Go, sending on a closed channel is always a panic — there is no error return.

## Key Concepts

- Sending on a closed channel panics (runtime panic, not compile error)
- Receiving from a closed buffered channel returns buffered values first, then zero values
- The comma-ok idiom (`v, ok := <-ch`) returns `ok=true` for buffered values even on closed channels
