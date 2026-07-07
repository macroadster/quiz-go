# Problem 095: String Immutability and Byte Indexing

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `strings`, `bytes`, `runes`, `immutability`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	s := "café"
	fmt.Println(len(s))
	fmt.Printf("%T %d\n", s[3], s[3])
}
```

## Question

What is the output of this program? (Note: `é` is encoded as two bytes in UTF-8: `0xC3 0xA9`)

## Options

- A) `4` then `uint8 233`
- B) `5` then `uint8 195`
- C) `5` then `uint8 169`
- D) `4` then `int32 233`
