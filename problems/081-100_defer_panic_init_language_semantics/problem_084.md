# Problem 084: Panic and Recover in Deferred Function

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `panic`, `recover`, `defer`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func safe() {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("recovered:", r)
		}
	}()
	panic("oops")
}

func main() {
	safe()
	fmt.Println("after safe")
}
```

## Question

What is the output of this program?

## Options

- A) `recovered: oops`
- B) `recovered: oops` then `after safe`
- C) `after safe`
- D) The program panics and crashes
