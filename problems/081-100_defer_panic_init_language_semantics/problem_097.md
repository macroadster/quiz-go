# Problem 097: Fallthrough in Switch

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `switch`, `fallthrough`, `control-flow`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	x := 1
	switch x {
	case 1:
		fmt.Println("one")
		fallthrough
	case 2:
		fmt.Println("two")
		fallthrough
	case 3:
		fmt.Println("three")
	case 4:
		fmt.Println("four")
	}
}
```

## Question

What is the output of this program?

## Options

- A) `one`
- B) `one` then `two`
- C) `one` then `two` then `three`
- D) `one` then `two` then `three` then `four`
