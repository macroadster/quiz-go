# Problem 034: Comparable Constraint with Generics — Solution

## Answer

**Correct: C) Compilation error: MySlice does not satisfy comparable**

In Go 1.20+, the `comparable` constraint in generics is defined to match only types that are "strictly comparable" — types for which `==` is guaranteed to never panic at runtime. `MySlice` is a struct containing a field `data []int`. Since slices are not comparable (you cannot use `==` on slices), a struct containing a slice field is also not comparable. Therefore, `MySlice` does not satisfy the `comparable` constraint, and `Contains(items, MySlice{data: []int{1}})` fails at compile time. The first call `Contains(ints, 2)` would compile fine since `int` is comparable, but the second call prevents the program from compiling at all. This behavior was refined in Go 1.20: in Go 1.18/1.19, `comparable` had slightly different semantics where some non-strictly-comparable types (like interfaces) could satisfy it, but structs with slice fields were never comparable in any version.

## Common LLM Mistakes

1. **Predicting runtime panic instead of compile error:** LLMs sometimes think that since `MySlice` is a struct, it's always comparable, and predict a runtime panic when the slice fields are compared. In reality, the compiler checks whether a struct's fields are all comparable before allowing it to satisfy `comparable`.
2. **Thinking all structs are comparable:** LLMs may apply the rule "structs are comparable if all fields are comparable" but then forget to actually check the fields. `MySlice` has a `[]int` field, which makes the entire struct non-comparable.
3. **Predicting true, true:** LLMs may assume deep equality semantics (like `reflect.DeepEqual`) when comparing structs, predicting both calls succeed and return `true`. Go's `==` operator uses shallow equality, and it's not even available for types with non-comparable fields.

## Key Concepts

- `comparable` constraint requires strictly comparable types (no runtime panic possible)
- Structs are comparable only if all their fields are comparable
- Slices, maps, and functions are not comparable, making structs containing them non-comparable
