# Problem 095: String Immutability and Byte Indexing — Solution

## Answer

**Correct: B)**

The output is `5` then `uint8 195`. The string `"café"` contains 5 bytes because the character `é` is encoded as two UTF-8 bytes (`0xC3` = 195 and `0xA9` = 169). The ASCII characters `c`, `a`, `f` each occupy one byte at indices 0, 1, 2, while `é` occupies indices 3 and 4. `len(s)` returns the byte length, not the rune count, so it returns `5`. Indexing a string with `s[3]` returns the byte at index 3, which is `0xC3` (decimal 195)—the first byte of the two-byte UTF-8 encoding of `é`. The type of a string index expression is `byte` (alias for `uint8`), not `rune` (`int32`). This demonstrates two critical Go string facts: `len()` counts bytes, and indexing yields bytes, not characters.

## Common LLM Mistakes

1. **Assuming len counts characters:** The most common mistake is thinking `len("café")` returns 4 (the number of visible characters). `len()` on a string returns the byte count, and `é` is two bytes in UTF-8, so the length is 5.
2. **Assuming s[i] returns a rune:** LLMs may think `s[3]` returns the rune `é` as an `int32`/`rune` with value 233 (the Unicode code point U+00E9). String indexing in Go returns a `byte` (`uint8`), not a `rune`. To iterate over runes, use `for _, r := range s`.
3. **Confusing UTF-8 bytes with the Unicode code point:** Models may mix up 233 (the Unicode code point of `é`) with 195 (the first UTF-8 byte `0xC3`). UTF-8 encoding splits the code point across multiple bytes.

## Key Concepts

- `len(s)` returns the byte length of a string, not the rune (character) count
- String indexing `s[i]` returns a `byte` (`uint8`), not a `rune`
- Non-ASCII characters occupy multiple bytes in UTF-8 encoding
