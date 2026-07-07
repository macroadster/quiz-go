# Problem 082: Defer LIFO Order

**Difficulty:** ⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `defer`, `LIFO`, `execution-order`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	for i := 0; i < 4; i++ {
		defer fmt.Print(i)
	}
	fmt.Print("!")
}
```

## Question

What is the output of this program?

## Options

- A) `!0123`
- B) `!3210`
- C) `0123!`
- D) `3210!`
