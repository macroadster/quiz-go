# Problem 016: Timer vs Ticker in Select — Solution

## Answer

**Correct: B)**

The ticker fires every 20ms and the timer fires once after 50ms. In the select loop, the ticker case will fire approximately 2-3 times before the timer fires. The exact count depends on scheduling latency and timer precision — the ticker fires at ~20ms and ~40ms (definite), and may or may not fire at ~60ms before the timer case at ~50ms is selected. When both timer and ticker fire around the same time, the select picks one pseudo-randomly. In practice, you typically see 2 ticks, but 3 is possible if the ticker at 60ms races with the timer at 50ms. The timer fires exactly once, at which point the function returns. The output will be at least one "T " followed by a newline and the timer message.

## Common LLM Mistakes

1. **Predicting exact tick count:** LLMs often compute 50/20=2.5 and round to exactly 2 ticks. Timer granularity and scheduling jitter mean the count could be 2 or 3, and the select's random choice when both are ready adds further non-determinism.
2. **Predicting the timer fires first:** LLMs may think the timer case is checked before the ticker case. Select has no priority — when both are ready, selection is random.
3. **Forgetting the timer fires only once:** LLMs may confuse Timer with Ticker and predict the timer fires repeatedly. `time.NewTimer` fires exactly once; `time.NewTicker` fires repeatedly.

## Key Concepts

- `time.NewTimer(d)` fires once after duration d; `time.NewTicker(d)` fires every d
- Timer precision and goroutine scheduling make exact tick counts non-deterministic
- `defer ticker.Stop()` prevents the ticker from continuing to fire after it's no longer needed
