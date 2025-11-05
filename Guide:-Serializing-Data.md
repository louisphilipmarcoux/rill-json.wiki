# Guide: Serializing Data (Stringify)

`rill-json` includes a "serializer" that can convert native Rust data structures into a JSON string. It does this using the `JsonValue` enum.

You must build a `JsonValue` instance yourself, and then you can call `.stringify()` or `.stringify_pretty()` on it.

---

### Building a `JsonValue`

The `JsonValue` enum has variants that map directly to JSON types:
* `JsonValue::Null`
* `JsonValue::Boolean(bool)`
* `JsonValue::Number(f64)`
* `JsonValue::String(String)`
* `JsonValue::Array(Vec<JsonValue>)`
* `JsonValue::Object(HashMap<String, JsonValue>)`

### Example: Creating a Complex Object

```rust
use rill_json::JsonValue;
use std::collections::HashMap;

// 1. Create native Rust data
let mut user_data = HashMap::new();
user_data.insert(
    "username".to_string(),
    JsonValue::String("ada_l".to_string())
);
user_data.insert(
    "id".to_string(),
    JsonValue::Number(1815.0)
);
user_data.insert(
    "projects".to_string(),
    JsonValue::Array(vec![
        JsonValue::String("Analytical Engine".to_string()),
        JsonValue::String("Difference Engine".to_string())
    ])
);
user_data.insert(
    "active".to_string(),
    JsonValue::Boolean(false)
);

// 2. Wrap it in the JsonValue::Object variant
let json_object = JsonValue::Object(user_data);

// 3. Stringify it!

// --- Compact Version ---
// Ideal for sending over a network.
let compact_string = json_object.stringify();
println!("{}", compact_string);
// Output (order may vary): 
// {"active":false,"projects":["Analytical Engine","Difference Engine"],"id":1815,"username":"ada_l"}


// --- Pretty Version ---
// Ideal for logging or saving to a config file.
let pretty_string = json_object.stringify_pretty();
println!("{}", pretty_string);
// Output (order may vary):
// {
//   "active": false,
//   "projects": [
//     "Analytical Engine",
//     "Difference Engine"
//   ],
//   "id": 1815,
//   "username": "ada_l"
// }