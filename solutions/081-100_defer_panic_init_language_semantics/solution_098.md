# Problem 098: Switch with No Condition — Solution

## Answer

**Correct: B)**

The output is `medium`. A `switch` statement without an expression is equivalent to `switch true`—each case is evaluated as a boolean expression, and the first case that evaluates to `true` is executed. `x > 100` is `false` (42 is not > 100). `x > 40` is `true` (42 > 40), so `"medium"` is printed and the switch exits. Even though `x > 40` appears again in the next case and `x > 0` is also true, Go executes only the first matching case. There is no implicit fallthrough, and duplicate case expressions in a tagless switch are allowed (they're boolean expressions, not constant values). Only the first match executes.

## Common LLM Mistakes

1. **Expecting multiple cases to match:** LLMs sometimes output both `medium` and `also medium`, thinking all true cases execute. In Go, only the first matching case runs, then the switch exits. There is no implicit fallthrough.
2. **Expecting "small" to print:** Some models skip to `x > 0` because it seems like the simplest true condition. Go evaluates cases top-to-bottom and stops at the first match.
3. **Thinking duplicate case expressions cause a compile error:** Models may believe `case x > 40` appearing twice causes an error. In a tagless switch, case expressions are arbitrary boolean expressions, and duplicates are permitted (unlike typed switches with constant values).

## Key Concepts

- A switch without an expression is equivalent to `switch true`
- Cases are evaluated top-to-bottom; the first true case executes
- No implicit fallthrough—only one case body runs
