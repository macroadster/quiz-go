# Problem 079: Map with Slice Key (Compilation Error) — Solution

## Answer

**Correct: C)**

Compilation error: invalid map key type `[]int`

The Go specification requires that map key types must be comparable—that is, they must support the `==` and `!=` operators. Arrays (`[2]int`) are comparable because they have a fixed size and their element type (`int`) is comparable, so `map[[2]int]string` is valid. Slices (`[]int`), however, are not comparable in Go. They can only be compared to `nil` using `==`, but two slice values cannot be compared to each other. Therefore, `map[[]int]string` is rejected at compile time with the error "invalid map key type []int." The code never reaches execution because the compiler catches this error statically. Note that `m1` using `[2]int` as a key is perfectly legal and would work correctly.

## Common LLM Mistakes

1. **Predicting a runtime panic instead of a compile error:** LLMs sometimes believe that map key validity is checked at runtime (as with interface values containing non-comparable types). For concrete types, the compiler checks comparability statically.
2. **Assuming both array and slice keys are valid:** LLMs may not distinguish between arrays and slices in terms of comparability. Arrays are comparable; slices are not.
3. **Assuming both are invalid:** Option D claims `[2]int` is also an invalid key type. Arrays with comparable element types are always valid map keys, unlike slices.

## Key Concepts

- Map keys must be comparable types (support `==` and `!=`)
- Arrays are comparable if their element type is comparable
- Slices, maps, and functions are never comparable and cannot be used as map keys
