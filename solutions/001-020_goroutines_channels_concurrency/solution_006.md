# Problem 006: The Coin Flip Select — Solution

## Answer

**Correct: C)**

When multiple cases in a `select` statement are ready simultaneously, the Go specification mandates that one is chosen uniformly at pseudo-random. There is no priority based on case ordering. Both `ch1` and `ch2` are buffered channels with values available, so both cases are ready. The runtime will randomly pick one. Running this program many times will show roughly equal distribution between "one" and "two." This is a deliberate design decision to prevent starvation — if select favored the first case, channels listed later could be starved when an earlier channel is always ready. The Go specification (§Select statements) explicitly states: "If one or more of the communications can proceed, a single one that can proceed is chosen via a uniform pseudo-random selection."

## Common LLM Mistakes

1. **Assuming first-case priority:** LLMs frequently predict the first case is selected, perhaps by analogy with `switch` fall-through in other languages or assuming top-to-bottom evaluation determines selection.
2. **Predicting deterministic behavior:** LLMs may claim the output is always one specific value. The key insight is that the specification requires uniform pseudo-random selection among ready cases.
3. **Confusing evaluation order with selection:** While channel operands in select cases are evaluated top-to-bottom and left-to-right, this evaluation order does not affect which ready case is ultimately selected.

## Key Concepts

- When multiple select cases are ready, one is chosen via uniform pseudo-random selection
- Select case ordering does not imply priority
- This prevents starvation of channels listed in later cases
