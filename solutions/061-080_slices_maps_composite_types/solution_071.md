# Problem 071: Slice Header Size and Copy Semantics — Solution

## Answer

**Correct: B)**

`24` / `[999 2 3]`

A slice in Go is represented internally as a 3-field struct: a pointer to the backing array (8 bytes on 64-bit), a length (8 bytes), and a capacity (8 bytes), totaling 24 bytes. `unsafe.Sizeof(s)` returns 24 regardless of how many elements the slice contains, because it measures the size of the slice header, not the backing array. When `mutate(s)` is called, the slice header is copied—the function receives its own copy of the pointer, length, and capacity. The line `s[0] = 999` writes through the shared pointer to the original backing array, so this change is visible in `main`. However, the subsequent `append(s, 4, 5, 6, 7, 8)` exceeds the slice's capacity (which is 3), so Go allocates a new, larger backing array and copies the data into it. The local variable `s` inside `mutate` now points to this new array. The assignment `s[0] = -1` modifies the new array, not the original. Back in `main`, `s` still points to the original array where `s[0]` is 999.

## Common LLM Mistakes

1. **Reporting `unsafe.Sizeof` as the total data size:** LLMs sometimes compute `unsafe.Sizeof(s)` as `3 * 8 = 24` for the right reason but may also incorrectly try to compute it based on element count. `Sizeof` always returns the header size (24), regardless of length.
2. **Predicting `[-1 2 3]`:** LLMs miss that `append` beyond capacity allocates a new backing array. The `s[0] = -1` after the append writes to the new array, not the original one seen by `main`.
3. **Predicting `[1 2 3]`:** Some LLMs believe the slice is fully copied on function call (including the backing array), so `s[0] = 999` wouldn't affect the caller. Only the 24-byte header is copied; the backing array is shared.

## Key Concepts

- A slice header is a 24-byte struct on 64-bit systems (pointer + length + capacity)
- Passing a slice to a function copies the header; modifications through the pointer are visible to the caller
- Append beyond capacity allocates a new backing array; subsequent writes go to the new array
