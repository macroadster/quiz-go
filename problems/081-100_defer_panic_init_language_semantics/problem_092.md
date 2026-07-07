# Problem 092: Short Variable Declaration Requires One New Variable

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `short-declaration`, `:=`, `redeclaration`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	x := 1
	y := 2
	fmt.Println(x, y)
	x, y := 3, 4
	fmt.Println(x, y)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `1 2` then `3 4`
- B) Compilation error: no new variables on left side of `:=`
- C) `1 2` then `1 2`
- D) Compilation error: `x` redeclared in this block
