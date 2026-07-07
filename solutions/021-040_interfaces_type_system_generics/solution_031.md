# Problem 031: Comparable Interface Values in Maps — Solution

## Answer

**Correct: C) Runtime panic: hash of unhashable type []int**

Go allows `interface{}` (or `any`) as a map key type because the `interface{}` type is technically comparable at the language level — the compiler permits `==` on interface values. However, the actual comparability depends on the dynamic type stored in the interface at runtime. When `m[1]` and `m["hello"]` are executed, they work fine because `int` and `string` are comparable types with well-defined hash functions. But when `m[[]int{1}]` is executed, the runtime attempts to hash a `[]int` value, which is not a comparable type (slices do not support `==`). This causes a runtime panic: "hash of unhashable type []int". The compiler cannot catch this error because it cannot know at compile time what dynamic types will be stored in the `interface{}` keys. This is a key distinction between compile-time type safety and runtime type checking in Go's interface system.

## Common LLM Mistakes

1. **Predicting a compilation error:** LLMs often reason that since slices aren't comparable, the compiler should reject `[]int` as a map key. But the map key type is `interface{}`, not `[]int` — the compiler only checks that `interface{}` is comparable, which it is at the type level. The dynamic type check happens at runtime.
2. **Thinking all interface values are valid map keys:** Some LLMs assume that since `interface{}` is the key type and it's comparable, any value wrapped in it can be used. They miss the runtime constraint that the dynamic type must also be comparable.
3. **Predicting the program prints 3:** LLMs may skip the runtime check entirely and assume all three insertions succeed, counting three entries in the map.

## Key Concepts

- `interface{}` is statically comparable but dynamically constrained
- Map keys must have comparable dynamic types; violations cause runtime panics
- Slices, maps, and functions are not comparable and cannot be used as map keys even through interfaces
