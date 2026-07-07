# Problem 063: Nil Slice vs Empty Slice

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `nil-slice`, `empty-slice`, `len`, `cap`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var a []int
	b := []int{}
	c := make([]int, 0)

	fmt.Println(a == nil, b == nil, c == nil)
	fmt.Println(len(a), len(b), len(c))

	a = append(a, 1)
	b = append(b, 1)
	c = append(c, 1)
	fmt.Println(len(a), len(b), len(c))
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `true false false` / `0 0 0` / `1 1 1`
- B) `true true true` / `0 0 0` / `1 1 1`
- C) `true false false` / `0 0 0` / `panic: append to nil slice`
- D) Compilation error: cannot compare slice to nil
