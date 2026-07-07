# Problem 086: Panic with Runtime Error vs Explicit Panic

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `panic`, `recover`, `runtime-error`, `type-assertion`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	defer func() {
		r := recover()
		switch r.(type) {
		case string:
			fmt.Println("string panic")
		case error:
			fmt.Println("error panic")
		default:
			fmt.Println("other panic")
		}
	}()

	var s []int
	_ = s[0]
}
```

## Question

What does this program print?

## Options

- A) `string panic`
- B) `error panic`
- C) `other panic`
- D) The program crashes without printing anything
