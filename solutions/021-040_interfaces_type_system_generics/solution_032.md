# Problem 032: Generic Type Constraint with ~ — Solution

## Answer

**Correct: A) 73.2 followed by 197.2**

The tilde `~` prefix in a type constraint means "any type whose underlying type is...". The constraint `~float64` matches not just `float64` itself, but any named type whose underlying type is `float64`. Both `Celsius` and `Fahrenheit` are defined as `type Celsius float64` and `type Fahrenheit float64`, meaning their underlying type is `float64`. Therefore, both satisfy the `Numeric` constraint. The `double` function multiplies the input by 2 and returns the same type. `double(Celsius(36.6))` returns `Celsius(73.2)`, and `double(Fahrenheit(98.6))` returns `Fahrenheit(197.2)`. When printed with `fmt.Println`, these display as `73.2` and `197.2` respectively. Without the tilde, the constraint `float64` would only match the exact type `float64`, and both `Celsius` and `Fahrenheit` would fail to satisfy it. The tilde operator is essential for making generic functions work with user-defined types built on primitive types.

## Common LLM Mistakes

1. **Forgetting what ~ does:** LLMs sometimes treat `~float64` as identical to `float64`, predicting that named types like `Celsius` won't satisfy the constraint. The `~` is the critical operator that matches underlying types, not just the exact named type.
2. **Thinking arithmetic operators don't work with type parameters:** Some LLMs predict that `v * 2` won't compile because `T` is a type parameter. However, since the constraint guarantees the underlying type is `float64`, arithmetic operators are permitted per the Go generics spec.
3. **Predicting only one type works:** LLMs sometimes think the constraint is somehow tied to the first usage and predict that `Fahrenheit` fails while `Celsius` succeeds, or vice versa. The constraint is evaluated independently for each instantiation.

## Key Concepts

- `~T` in constraints matches any type with underlying type `T`
- Named types like `type Celsius float64` have underlying type `float64`
- Arithmetic operators work on type parameters when the constraint guarantees numeric underlying types
