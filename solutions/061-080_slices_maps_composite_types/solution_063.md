# Problem 063: Nil Slice vs Empty Slice — Solution

## Answer

**Correct: A)**

`true false false` / `0 0 0` / `1 1 1`

A nil slice (`var a []int`) has a nil underlying pointer, while an empty slice literal (`[]int{}`) and `make([]int, 0)` have non-nil pointers to a zero-length array. This means `a == nil` is true, but `b == nil` and `c == nil` are both false. However, all three behave identically for `len`, `cap`, and `append`: `len` and `cap` return 0 for all of them, and `append` works correctly on all three. The Go specification explicitly states that `append` can be called on a nil slice—it simply allocates a new backing array. This is a deliberate design choice that allows code to use nil slices as valid empty collections without special-casing.

## Common LLM Mistakes

1. **Assuming append panics on nil slice:** LLMs often believe that appending to a nil slice causes a panic. The Go spec guarantees that `append` works on nil slices; it allocates a new backing array and returns a new slice header.
2. **Treating `make([]int, 0)` as nil:** LLMs sometimes conflate zero-length slices created via `make` with nil slices. `make([]int, 0)` returns a non-nil slice with a valid (though zero-length) backing array.
3. **Confusing `[]int{}` with nil:** The empty literal `[]int{}` creates a non-nil slice. Only `var a []int` (or explicit `a = nil`) produces a nil slice.

## Key Concepts

- `var s []T` is a nil slice (nil pointer, length 0, capacity 0)
- `[]T{}` and `make([]T, 0)` are non-nil empty slices
- `len`, `cap`, and `append` all work identically on nil and empty slices
