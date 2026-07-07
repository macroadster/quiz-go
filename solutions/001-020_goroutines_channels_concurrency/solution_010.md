# Problem 010: FIFO Channels and Capacity Tricks — Solution

## Answer

**Correct: A)**

Buffered channels in Go follow strict FIFO (First-In, First-Out) ordering. After sending 10, 20, and 30 into a channel with capacity 3, `len(ch)` returns 3 (the number of elements currently in the buffer) and `cap(ch)` returns 3 (the total buffer capacity). The first receive `<-ch` retrieves the oldest value, 10, because channels are FIFO queues. After this receive, the buffer contains {20, 30}, so `len(ch)` returns 2 while `cap(ch)` remains 3. The capacity of a channel is fixed at creation and never changes, unlike slices. The `len` function on channels returns the number of elements queued in the buffer, while `cap` returns the buffer size specified at channel creation.

## Common LLM Mistakes

1. **Predicting LIFO behavior:** LLMs sometimes predict the receive returns 30 (the last value sent), confusing channels with stacks. Go channels are strictly FIFO.
2. **Thinking len stays the same after receive:** LLMs may predict len remains 3 after a receive, not realizing that receiving decrements the count of buffered elements.
3. **Confusing len/cap semantics:** LLMs sometimes confuse the meanings of len and cap for channels versus slices, or predict that cap decreases after a receive.

## Key Concepts

- Buffered channels are strict FIFO queues
- `len(ch)` returns the number of currently buffered elements
- `cap(ch)` returns the fixed buffer capacity, which never changes
