# Problem 094: Integer Overflow Wraps Silently

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `overflow`, `integer`, `wrapping`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var x uint8 = 255
	x++
	
	var y int8 = 127
	y++
	
	fmt.Println(x, y)
}
```

## Question

What does this program print?

## Options

- A) `256 128`
- B) `0 -128`
- C) Runtime panic: integer overflow
- D) `0 0`
