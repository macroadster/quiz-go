# Problem 065: Slice Memory Leak via Sub-Slice — Solution

## Answer

**Correct: A)**

`2 1000000` / `2 2`

The function `getFirstTwo` returns `data[:2]`, which is a sub-slice of the original million-element slice. This sub-slice has length 2 but retains the full capacity of the original backing array (`1000000`), because a sub-slice merely adjusts the length and offset—it still points into the same underlying array. As long as this sub-slice is reachable, the garbage collector cannot reclaim the million-element backing array, even though only 2 elements are actually in use. This is the classic "slice memory leak" pattern. In contrast, `getFirstTwoCopy` allocates a new 2-element slice via `make` and uses `copy` to transfer only the needed elements. The result has both length and capacity of 2, and the original backing array becomes eligible for garbage collection once `big` is no longer referenced.

## Common LLM Mistakes

1. **Assuming sub-slices get their own capacity:** LLMs often believe that `data[:2]` creates a new slice with capacity 2. In reality, it shares the entire backing array and inherits a capacity equal to `cap(data) - 0 = 1000000`.
2. **Claiming capacity is `cap - low` with non-zero low:** If the sub-slice used a non-zero low index like `data[5:7]`, its capacity would be `cap(data) - 5`. LLMs sometimes get confused about exactly which formula applies.
3. **Not recognizing the GC implication:** Even though the problem asks about `len` and `cap` output, LLMs may miss that the key insight is about garbage collection—the large backing array stays alive because a sub-slice references it.

## Key Concepts

- Sub-slicing shares the original backing array; capacity reflects the full remaining array
- `copy` into a freshly allocated slice breaks the reference to the original backing array
- Retaining a small sub-slice of a large slice prevents GC of the entire original array
