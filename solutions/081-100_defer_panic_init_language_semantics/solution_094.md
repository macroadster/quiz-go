# Problem 094: Integer Overflow Wraps Silently — Solution

## Answer

**Correct: B)**

The output is `0 -128`. Go does not detect integer overflow at runtime—arithmetic on integer types wraps around silently using modular arithmetic. For `uint8` (range 0–255), incrementing `255` wraps to `0` because `(255 + 1) mod 256 = 0`. For `int8` (range −128 to 127), incrementing `127` wraps to `−128` because in two's complement representation, `0111_1111 + 1 = 1000_0000`, which is `−128`. There is no runtime panic, no compile-time error, and no saturation—the values simply wrap around. This behavior is defined by the Go specification: "Integer overflow is not detected at run time."

## Common LLM Mistakes

1. **Expecting a runtime panic:** Many LLMs predict a runtime panic for integer overflow, perhaps influenced by languages like Rust (in debug mode) or Swift that trap on overflow. Go silently wraps—this is specified behavior, not undefined behavior.
2. **Predicting 256 and 128:** Models may apply mathematical addition without considering the fixed-width type constraints. `uint8` cannot hold `256` and `int8` cannot hold `128`.
3. **Getting the signed wrap wrong:** Some models output `0 0`, correctly wrapping `uint8` but incorrectly wrapping `int8`. Two's complement wrapping of `127 + 1` gives `−128`, not `0`.

## Key Concepts

- Integer overflow wraps silently in Go (no runtime detection)
- Unsigned integers wrap using modular arithmetic (mod 2^n)
- Signed integers wrap following two's complement rules
