# Problem 074: Struct Padding and unsafe.Sizeof

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `struct-padding`, `alignment`, `unsafe.Sizeof`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"unsafe"
)

type X struct {
	a bool
	b int64
	c bool
}

type Y struct {
	a bool
	c bool
	b int64
}

func main() {
	fmt.Println(unsafe.Sizeof(X{}))
	fmt.Println(unsafe.Sizeof(Y{}))
}
```

## Question

Does this code compile? If so, what is the output on a 64-bit system?

## Options

- A) `10` / `10`
- B) `24` / `16`
- C) `16` / `16`
- D) `24` / `24`
