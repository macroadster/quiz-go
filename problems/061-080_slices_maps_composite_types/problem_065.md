# Problem 065: Slice Memory Leak via Sub-Slice

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `memory-leak`, `sub-slice`, `gc`, `backing-array`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func getFirstTwo(data []int) []int {
	return data[:2]
}

func getFirstTwoCopy(data []int) []int {
	result := make([]int, 2)
	copy(result, data[:2])
	return result
}

func main() {
	big := make([]int, 1_000_000)
	big[0], big[1] = 42, 99

	a := getFirstTwo(big)
	b := getFirstTwoCopy(big)

	fmt.Println(len(a), cap(a))
	fmt.Println(len(b), cap(b))
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `2 1000000` / `2 2`
- B) `2 2` / `2 2`
- C) `2 999998` / `2 2`
- D) `2 1000000` / `2 1000000`
