# Problem 020: The Mixed Select Menagerie — Solution

## Answer

**Correct: C)**

In this select statement, three channels are evaluated: a nil channel, a closed channel, and a buffered channel with a value. The nil channel case (`<-nilCh`) is skipped entirely — nil channels are never ready in a select. The closed channel case (`<-closedCh`) is immediately ready because receiving from a closed channel never blocks; it returns the zero value (0) with ok=false. The buffered channel case (`<-bufferedCh`) is also immediately ready because the buffer contains a value (7). Since both the closed and buffered channel cases are ready simultaneously, the Go specification requires the runtime to select one uniformly at random. Therefore, the output is non-deterministic: either "closed: 0 false" or "buffered: 7" on any given run. This problem combines three distinct channel states — nil (always blocks), closed (always ready with zero value), and buffered with data (ready) — to test deep understanding of how select interacts with each.

## Common LLM Mistakes

1. **Predicting only one possible output:** LLMs commonly pick just one answer, either "closed: 0 false" or "buffered: 7", not recognizing that both cases are ready and select picks randomly. They may incorrectly assume closed channels have priority (or no priority).
2. **Including the nil channel as a possibility:** LLMs sometimes predict that receiving from a nil channel in a select could return 0, confusing nil channel behavior (always blocks) with closed channel behavior (immediately returns zero value).
3. **Predicting a panic or deadlock:** LLMs may think selecting on a closed channel or nil channel causes a panic or deadlock. Neither does — a closed channel is always ready, and a nil channel is simply skipped in select.

## Key Concepts

- Nil channels are always skipped in select (they block forever)
- Closed channels are always immediately ready (return zero value, ok=false)
- When multiple cases are ready, select picks uniformly at random
