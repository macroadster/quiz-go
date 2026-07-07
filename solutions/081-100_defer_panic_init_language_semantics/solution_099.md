# Problem 099: Goto and Variable Declaration Restrictions — Solution

## Answer

**Correct: C)**

This code produces a compilation error: `goto done jumps over declaration of x`. The Go specification explicitly forbids a `goto` statement from jumping over variable declarations. Specifically, the spec states: "A 'goto' statement in a block cannot jump to a label inside an inner block of that block" and "executing the 'goto' statement must not cause any variables to come into scope that were not already in scope at the point of the goto." Since `x := 1` is a variable declaration between the `goto` statement and the `done:` label, the `goto` would skip the declaration of `x`, which Go prohibits at compile time. This restriction exists to prevent accessing uninitialized variables.

## Common LLM Mistakes

1. **Thinking goto skips the error:** LLMs often predict the output `done`, believing Go allows `goto` to skip over declarations as long as the skipped variable isn't used after the label. Go's restriction is stricter—any `goto` that jumps over a variable declaration is a compile error, regardless of whether the variable is used after the label.
2. **Confusing with other languages:** Models familiar with C may think `goto` over declarations is allowed (C permits it, though the variable would be uninitialized). Go's spec is explicit about forbidding this pattern.
3. **Predicting a "label not used" error:** Some models may confuse label usage rules. The label `done:` is used by the `goto done` statement, so it's not unused. The error is specifically about jumping over the variable declaration.

## Key Concepts

- `goto` cannot jump over variable declarations in Go
- This is a compile-time check, not a runtime check
- The restriction prevents variables from coming into scope without being initialized
