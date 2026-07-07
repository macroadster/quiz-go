# Problem 079: Map with Slice Key (Compilation Error)

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `map`, `slice`, `comparable`, `compilation-error`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	m1 := map[[2]int]string{
		{1, 2}: "pair",
	}

	m2 := map[[]int]string{
		{1, 2}: "pair",
	}

	fmt.Println(m1[[2]int{1, 2}])
	fmt.Println(m2[[]int{1, 2}])
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `pair` / `pair`
- B) `pair` / Panic: unhashable type []int
- C) Compilation error: invalid map key type `[]int`
- D) Compilation error: both `[2]int` and `[]int` are invalid map key types
