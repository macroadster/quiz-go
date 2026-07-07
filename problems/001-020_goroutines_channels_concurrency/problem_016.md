# Problem 016: Timer vs Ticker in Select

**Difficulty:** ⭐⭐⭐⭐  
**Category:** Goroutines, Channels & Concurrency  
**Tags:** `time.Timer`, `time.Ticker`, `select`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	timer := time.NewTimer(50 * time.Millisecond)
	ticker := time.NewTicker(20 * time.Millisecond)
	defer ticker.Stop()

	count := 0
	for {
		select {
		case <-ticker.C:
			count++
			fmt.Print("T ")
		case <-timer.C:
			fmt.Println("\ntimer fired after", count, "ticks")
			return
		}
	}
}
```

## Question

What is the output of this program?

## Options

- A) Exactly "T T \ntimer fired after 2 ticks"
- B) At least one "T " followed by "timer fired after N ticks" where N is 2 or 3
- C) timer fired after 0 ticks (timer always wins)
- D) Runs forever because the timer never fires
