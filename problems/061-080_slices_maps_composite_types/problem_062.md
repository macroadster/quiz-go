# Problem 062: Slice Aliasing After Append Within Capacity

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `slice-aliasing`, `append`, `shared-backing-array`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	s := make([]int, 2, 5)
	s[0], s[1] = 1, 2

	t := append(s, 3)
	u := append(s, 4)

	fmt.Println(t[2])
	fmt.Println(u[2])
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `3` / `4`
- B) `4` / `4`
- C) `3` / `3`
- D) Panic: index out of range
