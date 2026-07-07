# Problem 076: Copy Function Behavior — Solution

## Answer

**Correct: A)**

`3 [10 20 30]` / `0` / `0 [10 20 30]`

The built-in `copy` function copies `min(len(dst), len(src))` elements from `src` to `dst` and returns the number of elements copied. In the first call, `dst` has length 3 and `src` has length 5, so `copy` copies 3 elements and returns 3. The result is `dst = [10 20 30]`. In the second call, `nilSlice` has length 0 (nil slices have length 0), so `copy` copies `min(0, 5) = 0` elements and returns 0. Copying to or from a nil slice is perfectly safe—it simply copies zero elements. In the third call, `dst` has length 3 and `nilSlice` has length 0, so `copy` again copies `min(3, 0) = 0` elements and returns 0. Crucially, `dst` is not zeroed out—its existing contents `[10 20 30]` remain unchanged because zero elements were copied.

## Common LLM Mistakes

1. **Predicting a panic when copying to/from nil:** LLMs often assume that passing a nil slice to `copy` causes a panic. The `copy` function handles nil slices gracefully—it simply copies zero elements since `len(nil) == 0`.
2. **Assuming `copy` resizes the destination:** Some LLMs predict option B, thinking `copy` expands `dst` to accommodate all elements of `src`. The `copy` function never allocates or resizes; it only copies up to `min(len(dst), len(src))`.
3. **Believing `copy` from nil zeroes the destination:** Option D suggests `dst` becomes `[0 0 0]` after copying from a nil slice. Since zero elements are copied, `dst` is completely unmodified.

## Key Concepts

- `copy` returns `min(len(dst), len(src))` and never resizes either slice
- Copying to or from a nil slice is safe and copies zero elements
- `copy` only overwrites positions that actually receive copied elements; other positions are untouched
