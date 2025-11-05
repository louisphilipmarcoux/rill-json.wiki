Welcome to the rust-json-parser wiki!
# Welcome to the rill-json Wiki!

Welcome to the official wiki for `rill-json`, a fast, safe, and RFC 8259-compliant JSON parser and serializer built in 100% safe Rust.

The main [README.md](https://github.com/louisphilipmarcoux/rill-json) for the repository provides a quick-start guide. This wiki is for more in-depth documentation for users and contributors.

## Table of Contents

### For Users

* **[Guide: Using the Streaming Parser](https://github.com/louisphilipmarcoux/rill-json/wiki/Guide:-Using-the-Streaming-Parser)**
    * Learn how to use the `Iterator`-based parser for common, real-world tasks.
* **[API Reference](https://github.com/louisphilipmarcoux/rill-json/wiki/API-Reference)**
    * A detailed breakdown of all public items: `parse_streaming`, `ParserEvent`, `JsonValue`, and `ParseError`.
* **[Guide: Serializing Data (Stringify)](https://github.com/louisphilipmarcoux/rill-json/wiki/Guide:-Serializing-Data)**
    * A guide on using `JsonValue` to create your own JSON strings.

### For Contributors

* **[Architecture Overview](https://github.com/louisphilipmarcoux/rill-json/wiki/Architecture-Overview)**
    * A deep dive into the parser's design, performance optimizations (LUT & `memchr`), and module structure.
* **[How to Contribute](https://github.com/louisphilipmarcoux/rill-json/wiki/How-to-Contribute)**
    * Guidelines for submitting bug reports, feature requests, and pull requests.