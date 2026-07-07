# Problem 037: Type Assertion on Concrete Type (Not Interface) — Solution

## Answer

**Correct: B) Compilation error: cannot type assert on non-interface value of type int**

The Go specification states that a type assertion `x.(T)` requires `x` to be of interface type. In this code, `x` is declared as `int`, which is a concrete (non-interface) type. The compiler rejects the expression `x.(float64)` with an error message like "invalid type assertion: x.(float64) (non-interface type int on left)". Type assertions exist specifically to extract the dynamic type from an interface value — they are the mechanism for moving from the abstract interface world back to the concrete type world. Since `int` is already a concrete type, there is no dynamic type to extract, and the assertion is meaningless. If the goal is to convert an `int` to `float64`, the correct syntax is a type conversion: `y := float64(x)`. Type assertions and type conversions are fundamentally different operations in Go, despite their superficial syntactic similarity.

## Common LLM Mistakes

1. **Confusing type assertion with type conversion:** LLMs frequently confuse `x.(float64)` (type assertion, requires interface) with `float64(x)` (type conversion, works on concrete types). They may predict the code works and converts `42` to `42.0`.
2. **Predicting a runtime error:** Some LLMs think the code compiles but fails at runtime. Since `x` is a concrete `int` (not an interface), the compiler catches this immediately — there is no runtime check needed.
3. **Thinking the int is auto-boxed into an interface:** LLMs from languages with autoboxing (Java) may assume `x` is automatically wrapped in an `interface{}` before the type assertion. Go does not auto-box concrete values for type assertions; the variable must be explicitly declared as an interface type.

## Key Concepts

- Type assertions `x.(T)` require `x` to be an interface type
- Type conversions `T(x)` are used between concrete types
- The compiler statically rejects type assertions on non-interface values
