# Problem 053: Double-Checked Locking Patterns in Go

**Difficulty:** ⭐⭐⭐⭐⭐  
**Category:** Memory Model, Sync & Race Conditions  
**Tags:** `double-checked-locking`, `sync.Once`, `data-race`

## Problem Statement

Consider this code:

```go
package main

import (
	"fmt"
	"sync"
)

type Config struct {
	Value string
}

var (
	config *Config
	mu     sync.Mutex
)

func GetConfig() *Config {
	if config != nil { // first check (no lock)
		return config
	}
	mu.Lock()
	defer mu.Unlock()
	if config == nil { // second check (with lock)
		config = &Config{Value: "initialized"}
	}
	return config
}

func main() {
	var wg sync.WaitGroup
	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			c := GetConfig()
			if c.Value != "initialized" {
				fmt.Println("BUG: unexpected value")
			}
		}()
	}
	wg.Wait()
	fmt.Println("done:", config.Value)
}
```

## Question

Is this code correct?

## Options

- A) Yes — this is a standard double-checked locking pattern that is safe in Go
- B) No — the first read of `config` outside the lock is a data race; another goroutine may be writing to `config` inside the lock, and without synchronization the read has undefined behavior per the Go memory model
- C) No — it deadlocks because the first goroutine to acquire the lock never releases it
- D) Yes — pointer reads and writes are atomic on all architectures Go supports, so the unsynchronized read is safe
