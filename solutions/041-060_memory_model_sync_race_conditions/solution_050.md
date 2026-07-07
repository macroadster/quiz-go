# Problem 050: Happens-Before with Channel Operations — Solution

## Answer

**Correct: A)**

The print of `a` is guaranteed to observe `"hello, world"`. The Go memory model specifies a clear chain of happens-before relationships here. First, the assignment `a = "hello, world"` in `f()` happens-before the send `ch <- struct{}{}` because they are in the same goroutine and sequentially ordered (program order within a goroutine establishes happens-before). Second, the Go memory model rule for unbuffered channels states: "A send on an unbuffered channel happens-before the corresponding receive from that channel completes." Therefore, the send at (2) happens-before the receive at (3) completes. By transitivity: `a = "hello, world"` (1) →happens-before→ send (2) →happens-before→ receive (3) →happens-before→ `fmt.Println(a)` (4). This chain guarantees that the print at (4) observes the write at (1). This is the fundamental synchronization pattern in Go — using channels to establish happens-before ordering for non-channel data.

## Common LLM Mistakes

1. **Claiming channels only synchronize channel values:** LLMs sometimes state that a channel operation only synchronizes the value sent through the channel, not other memory. This is incorrect — the happens-before relationship established by channel operations extends to all memory writes that precede the send in program order.
2. **Questioning goroutine scheduling:** LLMs may worry that the goroutine might not have started yet. For an unbuffered channel, the receive `<-ch` will block the main goroutine until a corresponding send occurs, so the goroutine must have started and executed `f()` before the receive completes.
3. **Claiming buffered channels would break the guarantee:** Option D is a common misconception. While the specific memory model rule is stated differently for buffered vs unbuffered channels, both types establish happens-before. For buffered channels, the completion of a send happens-before the corresponding receive.

## Key Concepts

- Channel send happens-before the corresponding receive completes (unbuffered channels)
- Happens-before is transitive — it chains through program order and channel operations
- Channels synchronize all memory, not just the values sent through them
