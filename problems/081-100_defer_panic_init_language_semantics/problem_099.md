# Problem 099: Goto and Variable Declaration Restrictions

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Defer, Panic, Init & Language Semantics  
**Tags:** `goto`, `variable-declaration`, `compilation-error`

## Problem Statement

Consider this code:

```go
package main

import "fmt"

func main() {
	goto done
	x := 1
	fmt.Println(x)
done:
	fmt.Println("done")
}
```

## Question

Does this code compile? If so, what is the output?

## Options

- A) `done`
- B) `1` then `done`
- C) Compilation error: goto jumps over variable declaration
- D) Compilation error: label `done` defined and not used
