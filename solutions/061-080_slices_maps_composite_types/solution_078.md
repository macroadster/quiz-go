# Problem 078: Slice of Structs vs Slice of Pointers — Solution

## Answer

**Correct: B)**

`1 2 3` / `2 4 6`

When you range over a slice of structs (`[]Item`), the loop variable `item` receives a copy of each element. Modifying `item.Price *= 2` only modifies this local copy—the original struct in the slice is untouched. This is because Go's `range` clause copies each element into the iteration variable, and structs are value types. In contrast, when you range over a slice of pointers (`[]*Item`), the loop variable `p` receives a copy of each pointer. Since the pointer still points to the same `Item` in memory, modifying `p.Price *= 2` modifies the original `Item` through the pointer. After the loops, the struct slice `items` still has original prices `1, 2, 3`, while the pointer slice `ptrs` reflects the doubled prices `2, 4, 6`.

## Common LLM Mistakes

1. **Assuming range provides references to slice elements:** LLMs often believe that the iteration variable in `for _, item := range items` is a reference to the actual slice element. In Go, it's always a copy for value types like structs.
2. **Predicting both loops modify the originals:** LLMs may not distinguish between value and pointer receivers of range iteration, predicting option A where both slices are modified.
3. **Forgetting that pointer copies still point to the same object:** Some LLMs overcorrect and assume that since `range` copies values, even pointers would be "independent." The pointer is copied, but it still points to the same underlying `Item`.

## Key Concepts

- `range` over a slice of structs copies each struct into the loop variable
- Modifying the loop variable for value types does not affect the slice
- `range` over a slice of pointers copies the pointer, but modifications through the pointer affect the original
