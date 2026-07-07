# Problem 002: The Unbuffered Send — Solution

## Answer

**Correct: B)**

An unbuffered channel requires both a sender and a receiver to be ready simultaneously for communication to proceed. When `ch <- 42` is executed in `main`, the goroutine blocks waiting for a receiver. Since there is no other goroutine running (no `go` statement was used to start a concurrent receiver), the only goroutine (main) is blocked. The Go runtime detects that all goroutines are asleep and reports a fatal error: "all goroutines are asleep — deadlock!" The program never reaches the `fmt.Println(<-ch)` line. To fix this, either use a buffered channel `make(chan int, 1)` or start a goroutine to receive before sending.

## Common LLM Mistakes

1. **Treating unbuffered as buffered:** LLMs frequently forget that `make(chan int)` creates an unbuffered channel with zero capacity, incorrectly predicting the send will succeed and 42 will be printed.
2. **Assuming sequential send-then-receive works:** LLMs sometimes reason that `ch <- 42` stores the value and `<-ch` retrieves it, treating the channel like a variable rather than a synchronization primitive.
3. **Missing the deadlock detection:** Some LLMs predict the program hangs forever rather than producing a fatal error, not knowing that Go's runtime actively detects when all goroutines are blocked.

## Key Concepts

- Unbuffered channels (`make(chan T)`) have zero capacity and require synchronized send/receive
- A send on an unbuffered channel blocks until another goroutine receives
- Go runtime detects global deadlock when all goroutines are blocked
