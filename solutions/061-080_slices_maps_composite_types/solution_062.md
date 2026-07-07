# Problem 062: Slice Aliasing After Append Within Capacity — Solution

## Answer

**Correct: B)**

`4` / `4`

The slice `s` has length 2 and capacity 5. Both `append(s, 3)` and `append(s, 4)` operate on the same slice header (pointer to the same backing array, length 2, capacity 5). Since both appends fit within the existing capacity, neither triggers a reallocation. The first `append(s, 3)` writes 3 into index 2 of the backing array and returns `t` with length 3. The second `append(s, 4)` also starts from the original `s` (still length 2, capacity 5) and writes 4 into the same index 2 of the same backing array, overwriting the previously written 3. As a result, both `t[2]` and `u[2]` read from index 2 of the shared backing array, which now holds 4. This is identical to the aliasing trap in problem 061—when two appends share a backing array with spare capacity, the later write wins.

## Common LLM Mistakes

1. **Assuming each append gets its own copy:** LLMs frequently treat `append` as always creating a separate slice. When there is spare capacity, no new array is allocated, so both `t` and `u` alias the same backing memory.
2. **Believing `t` retains its independently written value:** Since `t` was assigned before `u`, LLMs assume `t[2]` still holds 3. But `t` and `u` share the same backing array, and the second append overwrites the value at index 2.
3. **Predicting A (3/4) by treating slices as independent:** This is the most common error—assuming Go slices behave like immutable data structures where each append produces an independent view.

## Key Concepts

- Appending within capacity reuses the existing backing array without allocation
- Multiple slices derived from the same base slice can alias the same memory
- The last write to a shared backing array slot determines the value seen by all aliases
