# Problem 089: Iota in Const Blocks

**Difficulty:** ⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `iota`, `const`, `enumeration`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

const (
	A = iota * 10
	B
	C
)

const (
	D = iota + 5
	E
)

func main() {
	fmt.Println(A, B, C, D, E)
}
```

## Question

What does this program print?

## Options

- A) `0 10 20 35 45`
- B) `0 10 20 5 6`
- C) `0 1 2 5 6`
- D) `0 10 20 30 40`
