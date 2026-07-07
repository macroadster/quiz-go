# Problem 075: Slice Full Slice Expression (Three-Index Slice)

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `three-index-slice`, `full-slice-expression`, `capacity`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	s := []int{0, 1, 2, 3, 4, 5, 6, 7}
	t := s[2:4:5]

	fmt.Println(len(t), cap(t))

	t = append(t, 99)
	fmt.Println(s[4])

	t = append(t, 88)
	fmt.Println(s[5])
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `2 3` / `99` / `88`
- B) `2 3` / `99` / `5`
- C) `2 6` / `99` / `88`
- D) `2 3` / `4` / `5`
