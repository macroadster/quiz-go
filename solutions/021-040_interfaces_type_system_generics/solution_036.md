# Problem 036: Interface with Unexported Methods — Solution

## Answer

**Correct: B) Compilation error: Cat does not implement animal.Mover (move method is unexported)**

When an interface contains unexported methods (lowercase names), those methods are scoped to the package where the interface is defined. The identifier `move` in `animal.Mover` refers to `animal.move`, which is distinct from `main.move`. Even though `Cat` has a method named `move() string` with an identical signature, it is `main.move`, not `animal.move`. In Go, unexported identifiers are package-scoped — two unexported identifiers with the same name from different packages are not the same identifier. Therefore, `Cat` does not satisfy `animal.Mover` because it doesn't have the method `animal.move`. The `Dog` type, being defined in the `animal` package, does have `animal.move` and satisfies `Mover`. Passing `d` (a `Dog`) to `animal.Describe` works fine, but passing `c` (a `Cat`) fails at compile time. This pattern is sometimes used deliberately to restrict interface implementation to a specific package.

## Common LLM Mistakes

1. **Thinking unexported methods work across packages:** LLMs often treat method names as globally unique strings, predicting that any type with a `move() string` method satisfies the interface. They miss that unexported identifiers are package-scoped, making `main.move` and `animal.move` different identifiers.
2. **Predicting option D (Dog also fails):** Some LLMs over-apply the unexported restriction and think even `Dog` can't satisfy `Mover` outside the `animal` package. `Dog` is defined in the `animal` package alongside `Mover`, so it naturally has the `animal.move` method.
3. **Predicting runtime behavior:** LLMs may think the code compiles and the mismatch is detected at runtime. Interface satisfaction for concrete types is always checked at compile time in Go.

## Key Concepts

- Unexported method names in interfaces are package-scoped
- Types outside the package cannot implement interfaces with unexported methods
- This is a deliberate mechanism to restrict interface implementation to a single package
