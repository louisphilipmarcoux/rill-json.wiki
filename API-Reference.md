This is a detailed reference for all public items exposed by the rill-json crate.

```rust pub fn parse_streaming(input: &'_ str) -> Result&lt;StreamingParser<'\_&gt;, ParseError>```

This is the main entry point for the streaming parser. It takes a JSON string slice and returns an Iterator over parser events.

- **Arguments:**
  - ```rust input: &'_ str``` : A string slice containing the JSON data to be parsed.
- **Returns:**
  - ```rust Ok(StreamingParser&lt;'\_&gt;)``` : A struct that implements the Iterator trait.
  - ```rust Err(ParseError)``` : An error if the input exceeds the 10MB size limit (this check happens before parsing).

```rust pub enum ParserEvent```

This enum represents the "events" that the ```rust StreamingParser``` yields.

- ```rust StartObject``` - The start of an object (```rust {```).
- ```rust EndObject``` - The end of an object (```rust }```).
- ```rust StartArray``` - The start of an array (\[).
- ```rust EndArray``` - The end of an array (\]).
- ```rust Key(String)``` - An object key (e.g., "name" in {"name": ...}).
- ```rust String(String)``` - A string value (e.g., "value" in ... : "value").
- ```rust Number(f64)``` - A number value (e.g., 123, 1.5, 1e10). All numbers are parsed as f64.
- ```rust Boolean(bool)``` - A boolean value (true or false).
- ```rust Null``` - A null value.

### pub enum JsonValue

This enum is a native Rust representation of any valid JSON value. It is primarily used for **serializing** data _into_ a JSON string.

- Null
- Boolean(bool)
- Number(f64)
- String(String)
- Array(Vec&lt;JsonValue&gt;)
- Object(HashMap&lt;String, JsonValue&gt;)

### impl JsonValue

Methods for serializing a JsonValue instance.

- pub fn stringify(&self) -> String
  - Serializes the JsonValue into a compact, minified JSON string.
  - Example: {"key":"value","id":1}
- pub fn stringify_pretty(&self) -> String
  - Serializes the JsonValue into a human-readable, indented ("pretty-printed") JSON string.
  - Example:  
        {  
        "key": "value",  
        "id": 1  
        }  

### pub struct ParseError

The error type returned by the parser.

- pub message: String - A human-readable description of what went wrong.
- pub line: usize - The 1-indexed line number where the error occurred.
- pub column: usize - The 1-indexed column number where the error occurred.