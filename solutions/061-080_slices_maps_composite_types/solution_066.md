# Problem 066: Map Iteration Order is Random — Solution

## Answer

**Correct: B)**

`false` — Go intentionally randomizes map iteration order

The Go runtime deliberately randomizes the starting point of map iteration on each `range` invocation. This is a design decision documented in the Go specification: "The iteration order over maps is not specified and is not guaranteed to be the same from one iteration to the next." With 3 elements, there are 6 possible orderings, and over 100 trials it is virtually certain that at least one will differ from the first. The randomization was introduced in Go 1.0 specifically to prevent developers from accidentally depending on a particular iteration order. Even with integer keys, maps do not iterate in sorted order—Go provides no ordering guarantees for any map key type.

## Common LLM Mistakes

1. **Assuming integer keys are iterated in sorted order:** LLMs trained on languages like Python (which preserves insertion order for dicts since 3.7) or Java (which has TreeMap) may assume Go maps with integer keys iterate in numerical order.
2. **Believing iteration order is stable within a single process run:** Some LLMs incorrectly claim that while order varies across runs, it stays consistent within a single process. Go randomizes the start position on each `range` call, not just per-process.
3. **Confusing the spec language with actual behavior:** The spec says order is "not specified," which some LLMs interpret as merely undefined rather than actively randomized. In practice, the Go runtime uses a random seed per iteration to enforce this.

## Key Concepts

- Go deliberately randomizes map iteration order per `range` invocation
- No key type (int, string, etc.) guarantees any particular iteration order
- To iterate in order, extract keys into a slice and sort them
