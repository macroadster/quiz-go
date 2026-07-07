# Problem 070: Array Value Semantics

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `array`, `value-semantics`, `copy`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func modify(arr [3]int) {
	arr[0] = 999
}

func main() {
	a := [3]int{1, 2, 3}
	b := a
	b[0] = 100

	modify(a)

	fmt.Println(a)
	fmt.Println(b)
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `[999 2 3]` / `[100 2 3]`
- B) `[1 2 3]` / `[100 2 3]`
- C) `[100 2 3]` / `[100 2 3]`
- D) `[1 2 3]` / `[1 2 3]`
