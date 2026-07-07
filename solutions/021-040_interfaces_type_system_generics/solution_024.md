# Problem 024: Type Switch Fallthrough — Solution

## Answer

**Correct: C) Compilation error: cannot fallthrough in type switch**

The Go specification explicitly states: "The 'fallthrough' statement is not permitted in a type switch." This is codified in the language spec under the "Fallthrough statements" section, which restricts `fallthrough` to expression switches only. The reason is fundamental: in a type switch, each case can bind the switch variable to a different type. If fallthrough were allowed from a `case int` to a `case string`, the variable's type would be ambiguous in the second case — it was bound as `int` in the first case but the second case expects `string`. This would break Go's type safety. The compiler rejects this code with an error message like "cannot fallthrough in type switch". This is different from regular expression switches, where `fallthrough` is permitted and causes execution to flow into the next case body unconditionally.

## Common LLM Mistakes

1. **Assuming type switches behave identically to expression switches:** LLMs often generalize from regular switch behavior and predict that fallthrough works the same way. They fail to recall the specific prohibition against fallthrough in type switches.
2. **Predicting runtime behavior instead of compile error:** Some LLMs assume the code compiles and then reason about what would happen at runtime if fallthrough executed, predicting output like "int\nstring". The prohibition is a compile-time error, not a runtime restriction.
3. **Thinking fallthrough is never allowed in any switch:** Conversely, some LLMs over-correct and believe fallthrough is deprecated or disallowed everywhere in Go. It is specifically prohibited only in type switches; expression switches fully support it.

## Key Concepts

- `fallthrough` is explicitly forbidden in type switches by the Go spec
- Type switches bind the variable to different types per case, making fallthrough semantically unsound
- Regular expression switches do permit `fallthrough`
