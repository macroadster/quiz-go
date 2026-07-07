# Problem 091: Variable Shadowing with := in Inner Scope — Solution

## Answer

**Correct: B)**

The output is `outer before: 1` then `inner: 10 20` then `outer after: 1`. The braces `{ }` introduce a new block scope. Inside this block, `x, y := 10, 20` is a short variable declaration that creates *new* variables `x` and `y` in the inner scope, even though `x` already exists in the outer scope. The inner `x` *shadows* the outer `x`—it is a completely separate variable. Modifying the inner `x` to `10` has no effect on the outer `x`, which remains `1`. When the block ends, the inner `x` and `y` go out of scope. The outer `x` is still `1`, so `outer after: 1` is printed. The variable `y` is used within the block (in the `fmt.Println`), so there is no "declared but not used" compilation error.

## Common LLM Mistakes

1. **Thinking := modifies the outer variable:** LLMs often output `outer after: 10`, believing that `:=` in an inner scope reassigns the existing outer variable. In Go, `:=` in a new block scope always creates a new variable, shadowing any outer variable with the same name.
2. **Predicting a compilation error for y:** Some models think `y` causes a "declared but not used" error. However, `y` is used in `fmt.Println("inner:", x, y)` within the same scope, so the compiler is satisfied.
3. **Confusing block scope with same-scope redeclaration:** Models may confuse this with the rule about `:=` in the same scope (where at least one variable must be new). Here, the braces create a distinct scope, so all variables in the `:=` are new.

## Key Concepts

- Short variable declarations (`:=`) in inner scopes create new variables that shadow outer ones
- Shadowed variables are completely independent—modifying the inner does not affect the outer
- Curly braces `{}` create new block scopes in Go
