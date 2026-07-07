# Problem 096: Rune Iteration vs Byte Iteration

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `range`, `runes`, `bytes`, `UTF-8`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	s := "Gö"
	for i, c := range s {
		fmt.Printf("%d:%c ", i, c)
	}
	fmt.Println()
	for i := 0; i < len(s); i++ {
		fmt.Printf("%d:0x%X ", i, s[i])
	}
}
```

## Question

What is the output? (Note: `ö` is UTF-8 encoded as `0xC3 0xB6`, two bytes.)

## Options

- A) `0:G 1:ö ` then `0:0x47 1:0xC3 2:0xB6`
- B) `0:G 1:ö ` then `0:0x47 1:0xF6`
- C) `0:G 2:ö ` then `0:0x47 1:0xC3 2:0xB6`
- D) `0:G 1:ö 2:ö ` then `0:0x47 1:0xC3 2:0xB6`
