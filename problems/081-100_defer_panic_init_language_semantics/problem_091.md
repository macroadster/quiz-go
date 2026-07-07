# Problem 091: Variable Shadowing with := in Inner Scope

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `variable-shadowing`, `short-declaration`, `scope`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	x := 1
	fmt.Println("outer before:", x)
	{
		x, y := 10, 20
		fmt.Println("inner:", x, y)
	}
	fmt.Println("outer after:", x)
}
```

## Question

What is the output of this program?

## Options

- A) `outer before: 1` then `inner: 10 20` then `outer after: 10`
- B) `outer before: 1` then `inner: 10 20` then `outer after: 1`
- C) Compilation error: `x` already declared
- D) Compilation error: `y` declared but not used
