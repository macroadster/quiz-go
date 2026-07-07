# Problem 061: Slice Append and Capacity Growth

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `append`, `capacity`, `backing-array`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	a := make([]int, 3, 4)
	a[0], a[1], a[2] = 10, 20, 30

	b := append(a, 40)
	c := append(a, 50)

	fmt.Println(a)
	fmt.Println(b)
	fmt.Println(c)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `[10 20 30]` / `[10 20 30 40]` / `[10 20 30 50]`
- B) `[10 20 30]` / `[10 20 30 50]` / `[10 20 30 50]`
- C) `[10 20 30]` / `[10 20 30 40]` / `[10 20 30 40]`
- D) Compilation error: cannot append to the same slice twice
