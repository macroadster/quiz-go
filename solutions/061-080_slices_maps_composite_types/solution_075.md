# Problem 075: Slice Full Slice Expression (Three-Index Slice) — Solution

## Answer

**Correct: B)**

`2 3` / `99` / `5`

The three-index slice `s[2:4:5]` creates a new slice `t` starting at index 2 of `s`, with length `4-2=2` and capacity `5-2=3`. The critical feature is that the capacity is limited to 3, even though the original slice `s` has capacity 8. The first `append(t, 99)` adds an element within `t`'s capacity (length goes from 2 to 3, capacity is 3), so it writes to the backing array at index 4 of `s`. Thus `s[4]` becomes 99. The second `append(t, 88)` now operates on a `t` that already has length 3 and capacity 3—there is no room left. This triggers a reallocation: a new backing array is created, and 88 is written there. Since `t` now points to a different backing array, `s[5]` is unaffected and remains 5. This is precisely why three-index slices exist: to limit capacity and force reallocation on append, preventing accidental overwrites of adjacent data in the original slice.

## Common LLM Mistakes

1. **Ignoring the capacity limit of three-index slices:** LLMs often compute the capacity as `cap(s) - low = 6` instead of `max - low = 3`. The third index explicitly sets the capacity ceiling.
2. **Predicting both appends write to the original array:** Without the three-index slice, the second append would still be within the original array's capacity. LLMs miss that the constrained capacity forces a reallocation on the second append.
3. **Confusing which append triggers reallocation:** The first append (length 2→3, cap 3) fits within capacity and writes to the shared array. The second append (length 3→4, cap 3) exceeds capacity and allocates. LLMs sometimes get the threshold wrong.

## Key Concepts

- `s[low:high:max]` creates a slice with capacity `max - low`, independent of the original slice's capacity
- Three-index slices prevent append from accidentally overwriting adjacent elements in shared backing arrays
- When append exceeds the constrained capacity, a new backing array is allocated
