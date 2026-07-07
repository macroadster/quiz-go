# Problem 035: Generic Type Instantiation with Struct Literals — Solution

## Answer

**Correct: A) 42 hello**

Generic types in Go are instantiated using square brackets for type arguments: `Pair[string, int]` creates a concrete type where `A` is `string` and `B` is `int`. This instantiated type can be used in struct literals just like any regular struct: `Pair[string, int]{First: "hello", Second: 42}`. The `Swap` function takes a `Pair[A, B]` and returns a `Pair[B, A]`, swapping the type parameter positions. When called with `p` (a `Pair[string, int]`), Go infers `A = string` and `B = int`, so the return type is `Pair[int, string]`. The function creates `Pair[int, string]{First: p.Second, Second: p.First}`, which is `Pair[int, string]{First: 42, Second: "hello"}`. Accessing `swapped.First` yields `42` (an `int`) and `swapped.Second` yields `"hello"` (a `string`), so the output is "42 hello". Go avoided the `<>` syntax used by Java/C# precisely to prevent parse ambiguities with comparison operators, choosing `[]` instead.

## Common LLM Mistakes

1. **Confusing First and Second after swap:** LLMs sometimes lose track of which field contains which value after the swap. The key is that `First` gets `p.Second` (which is `42`) and `Second` gets `p.First` (which is `"hello"`).
2. **Predicting parse ambiguity errors:** LLMs trained on C++/Java generics knowledge sometimes predict syntax errors because they associate generic instantiation with `<>` angle brackets. Go uses `[]` specifically to avoid such ambiguities.
3. **Thinking type inference doesn't work with generic struct return types:** Some LLMs believe that `Swap` needs explicit type arguments, like `Swap[string, int](p)`. Go can infer the type parameters from the concrete `Pair[string, int]` argument.

## Key Concepts

- Generic types use `[]` for instantiation: `TypeName[T1, T2]{...}`
- Generic functions can infer type parameters from instantiated generic type arguments
- Go chose `[]` over `<>` for generics syntax to avoid parse ambiguity
