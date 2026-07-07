# Problem 088: Init Function Side Effects and Blank Import — Solution

## Answer

**Correct: B)**

The output is `[var init1 init2]`. The Go specification states: "A package with no imports is initialized by assigning initial values to all its package-level variables and then calling all init functions in the order they appear in the source." All package-level variable initializers run first in declaration order: `order` is initialized to nil, then `var _ = func() int { ... }()` executes, appending `"var"`. Only after all variable initialization is complete do the `init()` functions run in source order: the first `init()` appends `"init1"`, then the second `init()` appends `"init2"`. This produces `[var init1 init2]`. The crucial rule is that variable initialization and `init()` execution are two separate phases—variables first, then inits.

## Common LLM Mistakes

1. **Thinking init and var initializers interleave by source order:** LLMs commonly output `[init1 var init2]`, believing that declarations are processed top-to-bottom with `init()` calls intermixed with variable initializations. The Go spec separates these into two phases: all variable initializations first, then all `init()` calls.
2. **Placing init functions before variable initialization:** Some models output `[init1 init2 var]`, thinking `init()` runs before package-level variable initializers. The spec is explicit that variables are initialized first.
3. **Ignoring blank identifier initialization:** Models may think `var _ = expr` skips evaluation because the result is discarded. The blank identifier still triggers the initializer expression; only the result assignment is discarded.

## Key Concepts

- All package-level variables are initialized before any `init()` functions run
- Variable initializers and `init()` calls are two separate phases, not interleaved
- `var _ = expr` evaluates `expr` during variable initialization phase
