# Problem 077: Map Zero Value Access — Solution

## Answer

**Correct: B)**

`0 0` / `true` / `true false`

When you access a non-existent key in a Go map, the map returns the zero value for the value type—no panic, no error. For `map[string]int`, the zero value is `0`. Since `m["alpha"]` exists with value `0` and `m["beta"]` does not exist, both `v1` and `v2` are `0`. The comparison `v1 == v2` is therefore `true`, which demonstrates the danger: you cannot distinguish between a key that exists with its zero value and a key that does not exist by looking at the returned value alone. The comma-ok idiom (`_, ok := m[key]`) is the only way to make this distinction. `ok1` is `true` because `"alpha"` exists, and `ok2` is `false` because `"beta"` does not exist.

## Common LLM Mistakes

1. **Predicting a panic for missing keys:** LLMs trained on languages that throw exceptions for missing keys (Python's `KeyError`, Java's `NullPointerException`) incorrectly predict option D. Go maps always return a value—never panic on read access.
2. **Confusing zero value with "not found":** Option A incorrectly shows both `ok` values as `true`. LLMs sometimes conflate the fact that a value is returned with the key being present. The comma-ok second return value is the only reliable presence check.
3. **Assuming `v1 == v2` is false because one key exists and the other doesn't:** The comparison operates on the integer values (both 0), not on whether the keys exist. LLMs may inject existence-awareness into the comparison.

## Key Concepts

- Accessing a non-existent map key returns the zero value of the value type without panic
- The comma-ok idiom (`v, ok := m[k]`) is required to distinguish "exists with zero value" from "does not exist"
- Map read access never panics (only nil map writes panic)
