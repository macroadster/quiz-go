# Problem 046: WaitGroup Reuse After Wait Returns — Solution

## Answer

**Correct: B)**

The program correctly prints all batch1 items, then all batch2 items, then `all done`. A `sync.WaitGroup` can be reused after `Wait` returns and the internal counter has reached zero. The Go documentation states: "A WaitGroup must not be reused before the previous call to Wait has returned." In this program, the first `wg.Wait()` blocks until all three batch1 goroutines call `Done`, at which point the counter is zero and `Wait` returns. After that, the program enters the second loop and calls `wg.Add(1)` for each new goroutine, incrementing the counter again. This is perfectly valid because `Wait` has already returned. The second `wg.Wait()` then blocks until the batch2 goroutines complete. The key constraint is that `Add` must not be called concurrently with or after `Wait` when the counter is at zero — but here, `Add` is called sequentially after the first `Wait` returns, so there is no violation.

## Common LLM Mistakes

1. **Claiming WaitGroups cannot be reused at all:** LLMs frequently state that a `sync.WaitGroup` is single-use and panics or causes undefined behavior when reused. The documentation explicitly allows reuse — the restriction is only that `Add` must not be called while a `Wait` is in progress if the counter is at zero.
2. **Confusing "reuse" with "concurrent reuse":** LLMs may conflate the valid sequential reuse pattern (wait → add → wait) with the invalid concurrent pattern (calling `Add` while `Wait` has been called but hasn't returned). The program in question does the former, which is safe.
3. **Predicting the second Wait returns immediately:** LLMs sometimes reason that the `WaitGroup` "remembers" its zero state and the second `Wait` returns instantly. The internal counter is correctly re-incremented by the `Add` calls before the second `Wait`, so it blocks properly.

## Key Concepts

- `sync.WaitGroup` can be reused after `Wait` returns and the counter is zero
- `Add` must not be called concurrently with `Wait` when the counter could reach zero
- Sequential reuse (Wait returns → Add → Wait) is the safe and intended pattern
