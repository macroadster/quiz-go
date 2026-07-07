# Problem 072: String to Byte Slice Conversion Copies

**Difficulty:** ⭐⭐⭐  
**Category:** Slices, Maps & Composite Types  
**Tags:** `string`, `byte-slice`, `immutability`, `copy`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	s := "hello"
	b := []byte(s)
	b[0] = 'H'

	fmt.Println(s)
	fmt.Println(string(b))
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `Hello` / `Hello`
- B) `hello` / `Hello`
- C) Panic: cannot modify string through byte slice
- D) Compilation error: cannot convert string to []byte
