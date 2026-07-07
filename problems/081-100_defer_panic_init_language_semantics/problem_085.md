# Problem 085: Recover Does Not Stop Other Deferred Functions

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `recover`, `defer`, `panic`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func f() {
	defer fmt.Println("first defer")
	defer func() {
		recover()
		fmt.Println("recovered")
	}()
	defer fmt.Println("third defer")
	panic("bang")
}

func main() {
	f()
	fmt.Println("returned")
}
```

## Question

What is the output of this program?

## Options

- A) `third defer` then `recovered` then `first defer` then `returned`
- B) `recovered` then `returned`
- C) `third defer` then `recovered` then `returned`
- D) `third defer` then `recovered` then `first defer` (then crash)
