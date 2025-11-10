# Welcome to the rill-json Wiki!

Welcome to the official wiki for `rill-json`, a fast, 100% safe [cite: 66], and RFC 8259-compliant JSON parser and serializer, built from scratch in Rust[cite: 66].

The main [README.md file](https://github.com/louisphilipmarcoux/rill-json) provides a quick-start guide[cite: 67]. This wiki is for more in-depth documentation for users and contributors[cite: 68].

## Core Philosophy

`rill-json` is built on three key principles:

1.  **Safety:** 100% safe Rust. The library uses `#![forbid(unsafe_code)]` to guarantee this.
2.  **Performance:** Designed for high-throughput scenarios. It uses advanced, safe techniques like byte-based lookup tables (LUTs) and `memchr` for SIMD-accelerated string parsing[cite: 29].
3.  **Low Memory:** The streaming parser is an `Iterator` [cite: 2], allowing you to parse gigabyte-sized files with a constant, tiny memory footprint[cite: 3].

## Table of Contents

### For Users

* **[Guide: Using the Streaming Parser](https://github.com/louisphilipmarcoux/rill-json/wiki/Guide:-Using-the-Streaming-Parser)**
    * Learn how to use the `Iterator`-based parser for common, real-world tasks[cite: 69].
* **[Guide: Serializing Data (Stringify)](https://github.com/louisphilipmarcoux/rill-json/wiki/Guide:-Serializing-Data)**
    * A guide on using `JsonValue` to create your own JSON strings[cite: 71].
* **[API Reference](https://github.com/louisphilipmarcoux/rill-json/wiki/API-Reference)**
    * A detailed breakdown of all public items: `parse_streaming`, `ParserEvent`, `JsonValue`, `JsonNumber`, and `ParseError`[cite: 70].

### For Contributors

* **[Architecture Overview](https://github.com/louisphilipmarcoux/rill-json/wiki/Architecture-Overview)**
    * A deep dive into the parser's design, performance optimizations (LUT & `memchr`), and module structure[cite: 72].
* **[How to Contribute](https://github.com/louisphilipmarcoux/rill-json/wiki/How-to-Contribute)**
    * Guidelines for submitting bug reports, feature requests, and pull requests[cite: 73].