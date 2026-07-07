# Problem 076: Copy Function Behavior

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `copy`, `builtin`, `nil-slice`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	src := []int{10, 20, 30, 40, 50}
	dst := make([]int, 3)

	n1 := copy(dst, src)
	fmt.Println(n1, dst)

	var nilSlice []int
	n2 := copy(nilSlice, src)
	fmt.Println(n2)

	n3 := copy(dst, nilSlice)
	fmt.Println(n3, dst)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `3 [10 20 30]` / `0` / `0 [10 20 30]`
- B) `5 [10 20 30 40 50]` / `0` / `0 [10 20 30]`
- C) `3 [10 20 30]` / Panic: copy to nil slice
- D) `3 [10 20 30]` / `0` / `0 [0 0 0]`
