# Problem 096: Rune Iteration vs Byte Iteration — Solution

## Answer

**Correct: A)**

The output is `0:G 1:ö ` then `0:0x47 1:0xC3 2:0xB6`. The `for i, c := range s` loop iterates over runes (Unicode code points). `G` is at byte index 0, and `ö` starts at byte index 1. The index `i` gives the byte offset where each rune starts, and `c` is the rune value. So we get `0:G 1:ö`. The second loop `for i := 0; i < len(s); i++` iterates over raw bytes. `s[0]` is `0x47` (ASCII 'G'), `s[1]` is `0xC3` (first byte of `ö`'s UTF-8 encoding), and `s[2]` is `0xB6` (second byte). This produces `0:0x47 1:0xC3 2:0xB6`. The key distinction is that `range` on a string decodes UTF-8 and yields runes with their byte offsets, while byte indexing accesses raw bytes.

## Common LLM Mistakes

1. **Confusing byte index with rune index:** LLMs often expect the `range` loop to produce `0:G 1:ö` with sequential indices 0, 1 for two characters. In this case the byte offset for `ö` happens to be 1 (since `G` is one byte), so the output looks sequential, but the index is always the byte offset, not the rune count.
2. **Expecting range to produce byte-level output:** Some models confuse `range` on strings with `range` on byte slices. `range` on a string decodes UTF-8 runes; to iterate bytes, you must use `[]byte(s)` or direct indexing.
3. **Getting the UTF-8 encoding wrong:** Models may use incorrect byte values for `ö`. The Unicode code point U+00F6 is encoded in UTF-8 as `0xC3 0xB6` (two bytes), not as a single byte `0xF6`.

## Key Concepts

- `for i, c := range s` iterates over runes, where `i` is the byte offset and `c` is the rune
- `for i := 0; i < len(s); i++` with `s[i]` iterates over raw bytes
- UTF-8 is a variable-width encoding; non-ASCII characters use multiple bytes
