# Problem 059: Channel Happens-Before: Buffered vs Unbuffered — Solution

## Answer

**Correct: B)**

The program prints `hello` with no data race. The Go memory model specifies happens-before rules for both buffered and unbuffered channels. For a buffered channel with capacity C, the memory model states: "The kth send to a channel happens-before the (k+C)th receive from that channel completes." For a channel with capacity 1, the 1st send happens-before the 1st receive completes (k=1, C=1, so send 1 happens-before receive 1). More intuitively, for any channel (buffered or unbuffered), the successful completion of a send (placing the value in the buffer for buffered channels, or handing it to a receiver for unbuffered) creates a happens-before relationship with the corresponding receive completing. In this code, `message = "hello"` happens-before the send `done <- struct{}{}` (program order within the goroutine). The send happens-before the receive `<-done` completes (channel happens-before rule). By transitivity, `message = "hello"` happens-before `fmt.Println(message)`, so the program is race-free.

## Common LLM Mistakes

1. **Claiming buffered channels don't synchronize:** LLMs often state that buffered channels decouple sender and receiver and therefore don't provide happens-before guarantees. While buffered channels allow the sender to proceed without waiting for a receiver, the happens-before relationship still exists between the completion of the send and the completion of the corresponding receive.
2. **Confusing "non-blocking send" with "no synchronization":** LLMs reason that since the send on a buffered channel doesn't block (if there's space), it doesn't synchronize. Blocking is about goroutine scheduling; happens-before is about memory visibility. A non-blocking send still establishes happens-before with the matching receive.
3. **Suggesting channel capacity affects the guarantee:** LLMs may claim that the guarantee holds only for capacity 1, or that larger buffers would break it. The happens-before rule applies to all buffered channels regardless of capacity — the kth send is paired with the (k+C)th receive, creating a well-defined ordering.

## Key Concepts

- Both buffered and unbuffered channels establish happens-before between send and receive
- For buffered channels: the kth send happens-before the (k+C)th receive completes
- Non-blocking sends still provide memory visibility guarantees via happens-before
