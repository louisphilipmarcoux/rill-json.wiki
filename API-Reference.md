This is a detailed reference for all public items exposed by the rill-json crate.

```pub fn parse_streaming(input: &'_ str) -> Result&lt;StreamingParser<'\_&gt;, ParseError>```

This is the main entry point for the streaming parser. It takes a JSON string slice and returns an Iterator over parser events.

- **Arguments:**
  - ```input: &'_ str``` : A string slice containing the JSON data to be parsed.
- **Returns:**
  - ```Ok(StreamingParser&lt;'\_&gt;)``` : A struct that implements the ```Iterator``` trait.
  - ```Err(ParseError)``` : An error if the input exceeds the 10MB size limit (this check happens before parsing).

```rust pub enum ParserEvent```

This enum represents the "events" that the ```StreamingParser``` yields.

- ```StartObject``` - The start of an object (```{```).
- ```EndObject``` - The end of an object (```}```).
- ```StartArray``` - The start of an array (```[```).
- ```EndArray``` - The end of an array (```]```).
- ```Key(String)``` - An object key (e.g., ```"name"```` in ```{"name": ...}```).
- ```String(String)``` - A string value (e.g., ```"value"``` in ```... : "value"```).
- ```Number(f64)``` - A number value (e.g., ```123```, ```1.5```, ```1e10```). All numbers are parsed as ```f64```.
- ```Boolean(bool)``` - A boolean value (```true``` or ```false```).
- ```Null``` - A ```null``` value.

```pub enum JsonValue```

This enum is a native Rust representation of any valid JSON value. It is primarily used for **serializing** data _into_ a JSON string.

- ```Null```
- ```Boolean(bool)```
- ```Number(f64)```
- ```String(String)```
- ```Array(Vec&lt;JsonValue&gt;)```
- ```Object(HashMap&lt;String, JsonValue&gt;)```

```impl JsonValue```

Methods for serializing a ```JsonValue``` instance.

- ```pub fn stringify(&self) -> String```
  - Serializes the ```JsonValue``` into a compact, minified JSON string.
  - Example: ```{"key":"value","id":1}```
- ```pub fn stringify_pretty(&self) -> String```
  - Serializes the ```JsonValue``` into a human-readable, indented ("pretty-printed") JSON string.
  - Example:
    ```
        {  
          "key": "value",  
          "id": 1  
        }
    ```

```pub struct ParseError```

The error type returned by the parser.

- ```pub message: String``` - A human-readable description of what went wrong.
- ```pub line: usize``` - The 1-indexed line number where the error occurred.
- ```pub column: usize``` - The 1-indexed column number where the error occurred.