# Problem 071: Slice Header Size and Copy Semantics

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `slice-header`, `unsafe.Sizeof`, `copy-semantics`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"unsafe"
)

func mutate(s []int) {
	s[0] = 999
	s = append(s, 4, 5, 6, 7, 8)
	s[0] = -1
}

func main() {
	s := []int{1, 2, 3}
	fmt.Println(unsafe.Sizeof(s))
	mutate(s)
	fmt.Println(s)
}
```

## Question

Does this code compile? If so, what is the output on a 64-bit system?

## Options

- A) `24` / `[-1 2 3]`
- B) `24` / `[999 2 3]`
- C) `12` / `[999 2 3]`
- D) `24` / `[1 2 3]`
