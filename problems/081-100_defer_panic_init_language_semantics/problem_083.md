# Problem 083: Named Return Values with Defer

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `defer`, `named-returns`, `closures`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func f() (result int) {
	defer func() {
		result *= 7
	}()
	return 6
}

func main() {
	fmt.Println(f())
}
```

## Question

What does this program print?

## Options

- A) `6`
- B) `42`
- C) `0`
- D) `7`
