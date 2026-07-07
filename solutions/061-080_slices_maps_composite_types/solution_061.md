# Problem 061: Slice Append and Capacity Growth — Solution

## Answer

**Correct: B)**

`[10 20 30]` / `[10 20 30 50]` / `[10 20 30 50]`

The slice `a` has length 3 and capacity 4, meaning there is exactly one slot available in the underlying array before a reallocation is needed. The first `append(a, 40)` writes 40 into that fourth slot and returns `b`, a slice with length 4 and capacity 4 that shares the same backing array as `a`. Critically, `a` itself is not modified—its length remains 3. The second `append(a, 50)` again starts from `a` (length 3, capacity 4) and writes 50 into the same fourth slot of the shared backing array, overwriting the 40 that was just placed there. It returns `c` with length 4. Since both `b` and `c` point to the same backing array and the fourth element was overwritten to 50, both `b[3]` and `c[3]` are 50. The slice `a` still has length 3 and shows `[10 20 30]` because its length was never updated.

## Common LLM Mistakes

1. **Assuming append creates independent copies:** LLMs often treat each `append` call as if it creates a new independent backing array. When the capacity is sufficient, `append` reuses the existing backing array, so both `b` and `c` share the same underlying memory and the second write overwrites the first.
2. **Ignoring that `a` is passed by value:** Each call to `append(a, ...)` receives the same slice header (pointer, length=3, capacity=4). The second `append` does not see the result of the first because `a` was never reassigned.
3. **Thinking `a` is modified by append:** LLMs sometimes believe `append` mutates the original slice's length. In Go, `append` returns a new slice header; the caller's variable is unchanged unless explicitly reassigned.

## Key Concepts

- `append` returns a new slice header and never modifies the length of the original slice variable
- When capacity is sufficient, `append` writes into the existing backing array without allocation
- Multiple appends from the same base slice can overwrite each other's data in the shared backing array
