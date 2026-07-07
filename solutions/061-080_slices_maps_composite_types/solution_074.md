# Problem 074: Struct Padding and unsafe.Sizeof — Solution

## Answer

**Correct: B)**

`24` / `16`

Go aligns struct fields to their natural alignment boundaries. On a 64-bit system, `bool` has size 1 and alignment 1, while `int64` has size 8 and alignment 8. For struct `X` with fields `a bool`, `b int64`, `c bool`: field `a` occupies byte 0, then 7 bytes of padding are inserted so that `b` starts at byte 8 (aligned to 8). Field `b` occupies bytes 8-15. Field `c` occupies byte 16, followed by 7 bytes of trailing padding to make the struct size a multiple of its largest alignment (8). Total: 24 bytes. For struct `Y` with fields `a bool`, `c bool`, `b int64`: fields `a` and `c` occupy bytes 0 and 1, then 6 bytes of padding are inserted so `b` starts at byte 8. Field `b` occupies bytes 8-15. No trailing padding is needed because the struct size (16) is already a multiple of 8. Total: 16 bytes. This demonstrates that field ordering significantly affects struct size due to padding rules.

## Common LLM Mistakes

1. **Computing size as sum of field sizes:** LLMs often add `1 + 8 + 1 = 10` and predict option A. This ignores alignment padding, which is a critical aspect of Go's memory layout.
2. **Assuming identical sizes regardless of field order:** LLMs may predict option C (16/16) or D (24/24), not recognizing that reordering fields changes the amount of padding needed. The fields are the same in both structs; only their order differs.
3. **Ignoring trailing padding:** Even if an LLM correctly computes internal padding, it may forget that structs need trailing padding to ensure arrays of the struct maintain proper alignment. The struct's total size must be a multiple of its largest field's alignment.

## Key Concepts

- Go pads struct fields to natural alignment boundaries (field alignment = field size for basic types)
- The struct's total size is rounded up to a multiple of the largest field alignment
- Field ordering affects struct size; grouping fields by decreasing size minimizes padding
