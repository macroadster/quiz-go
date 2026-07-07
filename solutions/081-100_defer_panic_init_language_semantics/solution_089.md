# Problem 089: Iota in Const Blocks — Solution

## Answer

**Correct: B)**

The output is `0 10 20 5 6`. In Go, `iota` resets to `0` at the beginning of each `const` block and increments by `1` for each const specification (each line in the block). In the first block: `A = iota * 10` gives `0 * 10 = 0`; `B` implicitly repeats the expression pattern `iota * 10`, so `B = 1 * 10 = 10`; `C = 2 * 10 = 20`. In the second block, `iota` resets to `0`: `D = iota + 5` gives `0 + 5 = 5`; `E` repeats the expression `iota + 5`, so `E = 1 + 5 = 6`. The key insight is that when a const specification omits the expression, it reuses the expression from the previous specification with the updated `iota` value.

## Common LLM Mistakes

1. **Thinking iota continues across const blocks:** LLMs sometimes don't reset `iota` to `0` for the second const block, producing values like `35 45` for `D` and `E`. Each `const (...)` block starts `iota` fresh at `0`.
2. **Forgetting expression repetition:** Some models think `B` and `C` get plain `iota` values (1, 2) instead of repeating the `iota * 10` expression pattern from `A`.
3. **Confusing iota increment rule:** Models may think iota increments per identifier rather than per const spec (line). In this example it doesn't matter since there's one identifier per line, but the spec says iota increments per ConstSpec.

## Key Concepts

- `iota` resets to 0 at each new `const` block
- `iota` increments by 1 for each const specification (line)
- Omitting an expression in a const spec repeats the previous expression with the new `iota`
