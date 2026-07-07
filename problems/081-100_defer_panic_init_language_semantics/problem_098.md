# Problem 098: Switch with No Condition

**Difficulty:** ⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `switch`, `tagless-switch`, `control-flow`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	x := 42
	switch {
	case x > 100:
		fmt.Println("big")
	case x > 40:
		fmt.Println("medium")
	case x > 40:
		fmt.Println("also medium")
	case x > 0:
		fmt.Println("small")
	default:
		fmt.Println("other")
	}
}
```

## Question

What does this program print?

## Options

- A) `medium` then `also medium`
- B) `medium`
- C) `small`
- D) `medium` then `also medium` then `small`
