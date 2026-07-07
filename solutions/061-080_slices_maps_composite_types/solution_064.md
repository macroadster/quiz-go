# Problem 064: Reslicing Beyond Length But Within Capacity — Solution

## Answer

**Correct: B)**

`3 4 [20 30 0]`

The slice `s` has length 3 and capacity 5. When we write `s[1:4]`, the high index 4 exceeds `len(s)` (which is 3) but does not exceed `cap(s)` (which is 5). Per the Go specification, for a simple slice expression `s[low:high]`, the indices must satisfy `0 <= low <= high <= cap(s)`. The check is against capacity, not length. The resulting slice `t` starts at index 1 of the backing array, has length `4 - 1 = 3`, and capacity `cap(s) - 1 = 4`. The elements of `t` are `s[1]=20`, `s[2]=30`, and the backing array element at index 3 which was never written to and thus holds the zero value `0`. This is a fundamental feature of Go slices: reslicing can expose elements beyond the current length up to the capacity.

## Common LLM Mistakes

1. **Expecting a panic because index exceeds length:** LLMs often confuse slice bounds checking with indexing bounds checking. `s[1:4]` checks against capacity (5), not length (3), so 4 is valid. Direct indexing `s[3]` would panic because it checks against length.
2. **Computing capacity incorrectly:** LLMs sometimes compute the capacity of `t` as `high - low` (which is 3) rather than `cap(s) - low` (which is 4). Capacity is measured from the start of the new slice to the end of the underlying array.
3. **Confusing reslicing rules for arrays vs slices:** For arrays, `s[low:high]` requires `high <= len(array)`. For slices, the bound is against capacity, making it possible to "recover" elements that are within the backing array but beyond the current length.

## Key Concepts

- Slice expressions `s[low:high]` require `high <= cap(s)`, not `high <= len(s)`
- Reslicing can expose previously inaccessible elements within the backing array's capacity
- The new slice's capacity is `cap(s) - low`, not `high - low`
