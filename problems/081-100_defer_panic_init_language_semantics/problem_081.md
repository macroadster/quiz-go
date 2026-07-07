# Problem 081: Defer Argument Evaluation at Call Time

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `defer`, `argument-evaluation`, `closures`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	x := 0
	defer fmt.Println("defer1:", x)
	defer func() { fmt.Println("defer2:", x) }()
	x = 42
	fmt.Println("main:", x)
}
```

## Question

What is the output of this program?

## Options

- A) `main: 42` then `defer2: 42` then `defer1: 42`
- B) `main: 42` then `defer2: 42` then `defer1: 0`
- C) `main: 42` then `defer2: 0` then `defer1: 0`
- D) `main: 42` then `defer1: 0` then `defer2: 42`
