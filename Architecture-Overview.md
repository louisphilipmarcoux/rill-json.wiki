# Architecture Overview

This document explains the internal design of `rill-json` for contributors.

The library is designed in two main stages, a classic compiler design that separates "lexing" from "parsing."



1.  **Tokenizer (Lexer):** `src/tokenizer.rs`
2.  **Parser (State Machine):** `src/parser.rs`

---

### 1. `src/tokenizer.rs` (The "Engine")

This is the performance-critical core of the library. It is an internal (`mod tokenizer`) module responsible for turning the raw input `&[u8]` into a stream of `Token`s (e.g., `LeftBrace`, `String("hello")`, `Comma`).

We achieved high performance *without* `unsafe` code by using two key techniques:

#### Byte-based Lookup Table (LUT)

Instead of a slow `match` statement on every character, we use a 256-entry static array (`BYTE_PROPERTIES`) as a lookup table. This allows us to classify *any* byte in a single, branchless array lookup.



* `BYTE_PROPERTIES[b' ' as usize]` -> `W` (Whitespace)
* `BYTE_PROPERTIES[b'{' as usize]` -> `S` (Structural)
* `BYTE_PROPERTIES[b't' as usize]` -> `L` (Literal)
* `BYTE_PROPERTIES[b'9' as usize]` -> `D` (Digit)
* `BYTE_PROPERTIES[b'"' as usize]` -> `Q` (Quote)
* `BYTE_PROPERTIES[b'z' as usize]` -> `0` (Invalid)

The main `Iterator::next` function in the tokenizer is just a `match` on this property, which is extremely fast.

#### `memchr` for String Parsing

The "hot path" for string parsing (`lex_string`) is skipping over long stretches of plain text. We use the `memchr` crate, which uses SIMD instructions (like AVX2) under the hood to find the next `"` or `\` byte.

1.  **Hot Path:** Scan for the closing `"`.
2.  Scan the content slice for `\`.
3.  If no `\` is found:
    * Run a quick loop to check for unescaped control characters.
    * Validate UTF-8 once.
    * Return the string.
4.  **Cold Path:** Only if `\` is found do we drop into the slow, byte-by-byte loop to build an escaped `String`.

This makes parsing strings without escapes (the common case) exceptionally fast.

---

### 2. `src/parser.rs` (The "Brains")

This is the "parser" stage. It implements a formal **State Machine**.

* It consumes the `Token`s from the `Tokenizer`.
* It tracks its current state in the `ParserState` enum (e.g., `ExpectValue`, `ExpectObjectKey`).
* It validates the *grammar* of the JSON. For example, if it's in state `ExpectObjectKey` and it receives a `Number` token, it knows this is a syntax error and returns a `ParseError`.
* When it sees a valid sequence, it emits a `ParserEvent` (e.g., `ParserEvent::Key(...)`).
* It uses a `state_stack: Vec<ParserState>` to handle nested objects and arrays.