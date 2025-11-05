# Guide: Using the Streaming Parser

The primary feature of `rill-json` is its high-performance, low-memory streaming parser. It works by turning the JSON input into an `Iterator` that you loop over, reacting to "events" as they are found. This means you can parse a 1GB file without ever loading more than a few bytes into memory at a time.



The main function is `parse_streaming()`, which returns a `Result<StreamingParser, ParseError>`.

---

### Basic Example: Finding a Single Value

This example (also in the `README.md`) shows how to find the *first* occurrence of a value associated with a key.

```rust
use rill_json::{parse_streaming, ParserEvent};

let json_data = r#"{ "name": "Babbage", "id": 1815 }"#;
let mut parser = parse_streaming(json_data).unwrap();
let mut found_name_key = false;

while let Some(event) = parser.next() {
    match event.unwrap() {
        // 1. We found a key...
        ParserEvent::Key(key) if key == "name" => {
            found_name_key = true;
        }
        // 2. ...so the *next* string event is our value.
        ParserEvent::String(value) if found_name_key => {
            println!("Found name: {}", value); // Prints "Babbage"
            break; // We're done, stop parsing.
        }
        // 3. Reset if we find any other value
        _ => {
            found_name_key = false;
        }
    }
}