# Problem 087: Init Function Ordering

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `init`, `execution-order`, `package-initialization`

## Problem Statement

Consider this code in a single file:

```go
package main

import "fmt"

var x = initX()

func initX() int {
	fmt.Print("V")
	return 1
}

func init() {
	fmt.Print("A")
}

func init() {
	fmt.Print("B")
}

func main() {
	fmt.Print("M")
}
```

## Question

What is the output of this program?

## Options

- A) `ABM`
- B) `VABM`
- C) `AVBM`
- D) Compilation error: multiple `init` functions in the same file
