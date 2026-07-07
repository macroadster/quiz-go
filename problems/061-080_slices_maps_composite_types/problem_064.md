# Problem 064: Reslicing Beyond Length But Within Capacity

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `reslice`, `capacity`, `length`, `panic`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	s := make([]int, 3, 5)
	s[0], s[1], s[2] = 10, 20, 30

	t := s[1:4]
	fmt.Println(len(t), cap(t), t)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) Panic: runtime error: index out of range
- B) `3 4 [20 30 0]`
- C) `2 3 [20 30]`
- D) Compilation error: slice bounds out of range
