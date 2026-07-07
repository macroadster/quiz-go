# Problem 080: Multi-Dimensional Slice and Shared Backing Arrays

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `multi-dimensional-slice`, `backing-array`, `aliasing`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	raw := make([]int, 9)
	for i := range raw {
		raw[i] = i + 1
	}

	grid := make([][]int, 3)
	for i := 0; i < 3; i++ {
		grid[i] = raw[i*3 : (i+1)*3]
	}

	grid[0] = append(grid[0], 99)

	fmt.Println(grid[0])
	fmt.Println(grid[1])
	fmt.Println(raw)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `[1 2 3 99]` / `[4 5 6]` / `[1 2 3 4 5 6 7 8 9]`
- B) `[1 2 3 99]` / `[99 5 6]` / `[1 2 3 99 5 6 7 8 9]`
- C) `[1 2 3 99]` / `[4 5 6]` / `[1 2 3 99 5 6 7 8 9]`
- D) `[1 2 3 99]` / `[5 6 7]` / `[1 2 3 99 5 6 7 8 9]`
