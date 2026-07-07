# Problem 097: Fallthrough in Switch — Solution

## Answer

**Correct: C)**

The output is `one` then `two` then `three`. In Go, `switch` cases do not fall through by default (unlike C/C++). The `fallthrough` keyword must be used explicitly to transfer control to the next case's body. When `x == 1`, `case 1` matches and prints `one`. The `fallthrough` statement transfers control to the body of `case 2` unconditionally—without checking whether `x == 2`. This prints `two`. Another `fallthrough` transfers to `case 3`, printing `three`. Since `case 3` does not have `fallthrough`, execution stops there. Crucially, `case 4` is not entered. `fallthrough` transfers to the next case body unconditionally, but only one level per `fallthrough` statement.

## Common LLM Mistakes

1. **Thinking fallthrough checks the next case condition:** LLMs sometimes believe `fallthrough` re-evaluates the next case expression. It does not—`fallthrough` unconditionally transfers control to the next case's body, regardless of whether the case condition matches.
2. **Predicting all four cases execute:** Some models output `one two three four`, thinking `fallthrough` cascades through all remaining cases. Each `fallthrough` only transfers to the immediately next case body. Since `case 3` lacks `fallthrough`, `case 4` is not reached.
3. **Expecting only "one":** Models familiar with Go's no-implicit-fallthrough rule may forget that explicit `fallthrough` exists and predict only the matching case executes.

## Key Concepts

- Go switch cases do not fall through by default (unlike C)
- `fallthrough` unconditionally transfers to the next case body without checking the condition
- `fallthrough` must be the last statement in a case clause
