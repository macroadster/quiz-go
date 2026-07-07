# Problem 073: Struct Comparability Rules — Solution

## Answer

**Correct: C)**

Compilation error: `B` contains `[]int` which is not comparable

The Go specification states that struct values are comparable if all their fields are comparable. The struct `A` contains `string` and `int`, both of which are comparable types, so `a1 == a2` is valid. However, struct `B` contains a `[]int` field, and slices are not comparable in Go (slices can only be compared to `nil`). Because `B` contains a non-comparable field, the expression `b1 == b2` is a compile-time error. This is not a runtime panic—the compiler statically analyzes the struct's field types and rejects the comparison before the program runs. Other non-comparable types include maps and functions; any struct containing these as fields becomes non-comparable.

## Common LLM Mistakes

1. **Predicting a runtime panic instead of a compile error:** LLMs sometimes think Go performs comparability checks at runtime (like interface comparisons). For concrete struct types, comparability is determined statically at compile time.
2. **Assuming slices can be compared with `==`:** LLMs trained on languages where arrays/lists support equality comparison (Python, JavaScript) incorrectly assume Go slices do too. In Go, slices can only be compared to the predeclared identifier `nil`.
3. **Believing the comparison compiles but returns false:** Option B suggests the code compiles and `b1 == b2` evaluates to `false`. Go does not allow the comparison to occur at all—it is rejected at compile time, not evaluated to any value.

## Key Concepts

- Struct comparability is determined by whether all fields are comparable types
- Slices, maps, and functions are not comparable (except to `nil`)
- Non-comparable structs cause compile-time errors when used with `==` or `!=`
