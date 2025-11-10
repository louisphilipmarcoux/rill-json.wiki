This document explains the internal design of `rill-json` for contributors[cite: 25].
The library is designed in two main stages, a classic compiler design that separates "lexing" from "parsing"[cite: 26, 27].


The flow is:
1.  **Raw `&[u8]` Input:** The `Tokenizer` consumes raw bytes[cite: 28].
2.  **`Tokenizer` (Lexer):** This is the "engine." It scans the bytes and produces `Token`s (e.g., `LeftBrace`, `String("hello")`, `Comma`)[cite: 28, 33].
3.  **`Parser` (State Machine):** This is the "brains." It consumes `Token`s, validates the grammar, and produces `ParserEvent`s (e.g., `StartObject`, `Key(...)`, `String(...)`)[cite: 33].
4.  **`ParserEvent` Output:** The user consumes these events from the `StreamingParser` iterator.

---

### 1. `src/tokenizer.rs` (The "Engine")

This is the performance-critical core of the library[cite: 28]. We achieved high performance *without* `unsafe` code by using two key techniques[cite: 29]:

#### Byte-based Lookup Table (LUT)

Instead of a slow `match` statement on every character, we use a 256-entry static array (`BYTE_PROPERTIES`) as a lookup table[cite: 30]. This allows us to classify *any* byte in a single, branchless array lookup.


* `BYTE_PROPERTIES[b' ' as usize]` -> `W` (Whitespace) [cite: 31]
* `BYTE_PROPERTIES[b'{' as usize]` -> `S` (Structural) [cite: 31]
* `BYTE_PROPERTIES[b't' as usize]` -> `L` (Literal) [cite: 31]
* `BYTE_PROPERTIES[b'9' as usize]` -> `D` (Digit) [cite: 31]
* `BYTE_PROPERTIES[b'"' as usize]` -> `Q` (Quote) [cite: 31]
* `BYTE_PROPERTIES[b'z' as usize]` -> `0` (Invalid) [cite: 31]

The main `Iterator::next` function in the tokenizer is just a `match` on this property, which is extremely fast.

#### `memchr` for String Parsing

The "hot path" for string parsing (`lex_string`) is skipping over long stretches of plain text. We use the `memchr` crate, which uses SIMD instructions (like AVX2) under the hood to find the next `"` or `\` byte.

1.  **Hot Path:** Scan for the closing `"` and the first `\`[cite: 32].
2.  If no `\` is found:
    * Run a quick loop to check for unescaped control characters.
    * Return a `Cow::Borrowed` slice of the original input **(zero-allocation)**.
3.  **Cold Path:** Only if a `\` is found do we drop into the slow, byte-by-byte loop to build an escaped `String` and return `Cow::Owned`[cite: 32].

This makes parsing JSON with many simple strings exceptionally fast.