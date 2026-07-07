# Problem 022: Pointer Receiver vs Value Receiver and Interface Satisfaction — Solution

## Answer

**Correct: B) Compilation error: Dog does not implement Speaker (Speak method has pointer receiver)**

The Go specification defines that the method set of a type `T` consists of all methods declared with receiver type `T` (value receivers), while the method set of type `*T` consists of all methods with receiver `T` or `*T`. Since `Speak` is declared with a pointer receiver `*Dog`, it belongs to the method set of `*Dog` but not to the method set of `Dog`. The assignment `var s Speaker = Dog{Name: "Rex"}` attempts to use a `Dog` value (not a pointer) to satisfy the `Speaker` interface, which requires `Speak() string`. Since `Dog`'s method set does not include `Speak`, the assignment fails at compile time. The fix would be to use `&Dog{Name: "Rex"}` instead, since `*Dog` does satisfy `Speaker`. This rule exists because a pointer receiver method may need to mutate the receiver, and storing a value in an interface creates a copy that is no longer addressable.

## Common LLM Mistakes

1. **Assuming automatic address-taking:** LLMs often know that `dog.Speak()` works on a variable `dog Dog` because Go automatically takes the address. They incorrectly extend this to interface satisfaction, not realizing that addressability rules differ — struct literals and interface-boxed values are not addressable.
2. **Confusing method call syntax with method set membership:** Go allows calling pointer-receiver methods on addressable values as syntactic sugar, but this does not add those methods to the value type's method set for interface satisfaction purposes.
3. **Predicting a runtime error instead of compile error:** Some LLMs assume the code compiles and then panics at runtime. Go's interface satisfaction is checked entirely at compile time for concrete type assignments.

## Key Concepts

- Method set of `T` includes only value-receiver methods
- Method set of `*T` includes both value-receiver and pointer-receiver methods
- Interface satisfaction requires the method set of the assigned type to be a superset of the interface's methods
