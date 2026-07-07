# Problem 090: Iota with Blank Identifier and Expressions

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `iota`, `blank-identifier`, `bit-shift`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

const (
	_  = iota
	KB = 1 << (10 * iota)
	MB
	GB
)

func main() {
	fmt.Println(KB, MB, GB)
}
```

## Question

What does this program print?

## Options

- A) `1024 1048576 1073741824`
- B) `1024 2048 4096`
- C) `10 20 30`
- D) `1 1024 1048576`
