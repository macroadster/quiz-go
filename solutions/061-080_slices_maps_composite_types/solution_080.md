# Problem 080: Multi-Dimensional Slice and Shared Backing Arrays — Solution

## Answer

**Correct: B)**

`[1 2 3 99]` / `[99 5 6]` / `[1 2 3 99 5 6 7 8 9]`

The key insight is understanding how `grid[0]` is constructed and how `append` interacts with the shared backing array. `grid[0] = raw[0:3]` creates a slice with length 3 and capacity 9 (the full remaining capacity of `raw` starting from index 0). When `append(grid[0], 99)` is called, the length of `grid[0]` is 3 and capacity is 9, so there is plenty of room. The append does not trigger a reallocation—it writes 99 directly into `raw[3]`, which is the same position as `grid[1][0]`. The assignment `grid[0] = append(grid[0], 99)` updates `grid[0]` to have length 4. Now `grid[1]` was created as `raw[3:6]`, and since `raw[3]` has been overwritten to 99, `grid[1]` shows `[99 5 6]`. The full `raw` array also reflects this overwrite: `[1 2 3 99 5 6 7 8 9]`. This demonstrates why multi-dimensional slices built from a single backing array are dangerous: appending to one row can corrupt adjacent rows.

## Common LLM Mistakes

1. **Assuming append allocates a new array:** LLMs often assume `append` always creates a new backing array. When capacity is sufficient (as it is here—capacity 9, length 3), `append` writes into the existing array, corrupting `grid[1]`'s first element.
2. **Predicting the original `raw` is unchanged:** Option A assumes the `raw` array is not modified. Since `grid[0]` shares `raw`'s backing array, writing to index 3 via `append` directly mutates `raw[3]`.
3. **Miscalculating capacities of sub-slices:** `raw[0:3]` has capacity `9 - 0 = 9`, not 3. `raw[3:6]` has capacity `9 - 3 = 6`. LLMs sometimes compute capacity as `high - low` instead of `cap(raw) - low`, leading to incorrect predictions about when reallocation occurs.

## Key Concepts

- Sub-slices of a shared backing array have capacity extending to the end of the original array
- Appending to one sub-slice within capacity overwrites data visible to adjacent sub-slices
- Three-index slices (`raw[0:3:3]`) should be used to limit capacity and prevent such overwrites
