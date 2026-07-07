# Problem 093: Type Conversion vs Type Assertion

**Difficulty:** ⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `type-conversion`, `type-assertion`, `interfaces`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	var x float64 = 65.9
	y := int(x)
	
	var i interface{} = "hello"
	s := i.(string)
	
	fmt.Println(y, s)
}
```

## Question

What does this program print?

## Options

- A) `66 hello`
- B) `65 hello`
- C) Compilation error: cannot convert `float64` to `int`
- D) Panic: interface conversion error
