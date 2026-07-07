# Problem 033: Generic Function Type Inference — Solution

## Answer

**Correct: A) [2 4 6]**

Go's type inference for generics can infer type parameters from function arguments. In this case, `MapSlice` has two type parameters: `S` constrained by `~[]E`, and `E` constrained by `any`. When called as `MapSlice(nums, func(n int) int { return n * 2 })`, the compiler infers `S` as `[]int` from the type of `nums`, and then infers `E` as `int` from the element type of `S` (since `S ~[]E` means `S`'s underlying type is a slice of `E`). The function callback `func(n int) int` is consistent with `func(E) E` where `E = int`, confirming the inference. The function creates a new `[]int` of length 3, applies the doubling function to each element, and returns `[2, 4, 6]`. The `~[]E` constraint using the tilde ensures this works with both plain slice types and named slice types. Go's type inference is powerful enough to handle these multi-parameter cases where one type parameter constrains another.

## Common LLM Mistakes

1. **Predicting inference failure:** LLMs sometimes believe Go's type inference cannot handle complex constraints like `S ~[]E` where one type parameter depends on another. Go 1.18+ type inference is specifically designed to handle such dependent type parameters through unification.
2. **Thinking make(S, len(s)) is invalid:** Some LLMs predict that `make` cannot be called with a type parameter. Since `S` is constrained to be a slice type (`~[]E`), the compiler knows `make(S, n)` is valid — `make` works with slice, map, and channel types.
3. **Confusing output format:** Some LLMs predict output like `[2, 4, 6]` with commas instead of Go's default `fmt.Println` format for slices, which uses spaces: `[2 4 6]`.

## Key Concepts

- Go generics support multi-parameter type inference from function arguments
- Type parameters can constrain each other (e.g., `S ~[]E`)
- `make` works with type parameters when the constraint guarantees a slice/map/channel type
