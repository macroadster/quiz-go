# Problem 026: Implicit Interface Satisfaction — Solution

## Answer

**Correct: A) quack! followed by I'm quacking like a duck!**

Go uses structural typing (often called "duck typing") for interface satisfaction. A type satisfies an interface if it implements all the methods declared by that interface — no explicit `implements` keyword is required. Both `Duck` and `Person` have a method `Quack() string` with a value receiver, which exactly matches the method required by the `Quacker` interface. Therefore, both types implicitly satisfy `Quacker` and can be passed to `makeNoise`. The program compiles without error and prints "quack!" from `Duck.Quack()` followed by "I'm quacking like a duck!" from `Person.Quack()`. This structural typing approach is a deliberate design choice in Go that enables decoupling between interface definition and implementation — the implementor need not even know the interface exists.

## Common LLM Mistakes

1. **Expecting explicit implementation declarations:** LLMs trained heavily on Java/C# patterns sometimes assume Go requires an explicit `implements` keyword or annotation, predicting a compilation error when `Person` doesn't declare it implements `Quacker`.
2. **Confusing structural typing with dynamic dispatch risk:** Some LLMs worry that structural typing means the match could fail at runtime. In Go, interface satisfaction for concrete types is always verified at compile time when the concrete type is known.
3. **Thinking only "related" types can satisfy an interface:** LLMs sometimes apply semantic reasoning, concluding that `Person` shouldn't be a `Quacker` because it's not semantically a duck. Go's type system is purely structural — if the methods match, the interface is satisfied regardless of naming or semantic intent.

## Key Concepts

- Go uses structural (implicit) interface satisfaction — no `implements` keyword
- Any type with matching method signatures satisfies an interface
- Interface satisfaction is checked at compile time for concrete type assignments
