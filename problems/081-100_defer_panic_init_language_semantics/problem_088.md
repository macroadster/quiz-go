# Problem 088: Init Function Side Effects and Blank Import

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `init`, `blank-import`, `side-effects`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

var order []string

func init() {
	order = append(order, "init1")
}

var _ = func() int {
	order = append(order, "var")
	return 0
}()

func init() {
	order = append(order, "init2")
}

func main() {
	fmt.Println(order)
}
```

## Question

What does this program print?

## Options

- A) `[init1 init2 var]`
- B) `[var init1 init2]`
- C) `[init1 var init2]`
- D) `[init2 init1 var]`
