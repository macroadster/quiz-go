# Problem 090: Iota with Blank Identifier and Expressions — Solution

## Answer

**Correct: A)**

The output is `1024 1048576 1073741824`. In this const block, `iota` starts at `0`. The first spec `_ = iota` discards `iota=0` using the blank identifier. For `KB`, `iota=1`, so `KB = 1 << (10 * 1) = 1 << 10 = 1024`. For `MB`, the expression `1 << (10 * iota)` is repeated with `iota=2`: `MB = 1 << (10 * 2) = 1 << 20 = 1048576`. For `GB`, `iota=3`: `GB = 1 << (10 * 3) = 1 << 30 = 1073741824`. This is the idiomatic Go pattern for defining byte-size constants (KB, MB, GB, etc.) using bit shifts with iota.

## Common LLM Mistakes

1. **Getting the blank identifier iota value wrong:** LLMs sometimes think the blank identifier doesn't consume an `iota` value, making `KB` use `iota=0` instead of `iota=1`. The blank identifier still counts as a const spec and increments `iota`.
2. **Miscalculating bit shifts:** Some models compute `1 << 10 = 1024` correctly but then think MB should be `1 << 11 = 2048` instead of `1 << 20 = 1048576`, confusing the `10 * iota` expression with just `iota`.
3. **Thinking the first spec expression carries forward:** Models may think all subsequent specs use `_ = iota` (the first spec's expression) instead of `1 << (10 * iota)` (the KB spec's expression). The expression that repeats is the last explicitly written one.

## Key Concepts

- The blank identifier `_` consumes an iota value (increments the iota counter)
- Expression repetition uses the most recent explicitly written expression
- `1 << (10 * iota)` is the idiomatic Go pattern for byte-size constants
