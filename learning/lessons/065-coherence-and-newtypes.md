# Trait coherence and the newtype pattern

Coherence prevents conflicting trait implementations. The orphan rules require a local trait or suitable local type in an implementation and impose extra ordering rules for generics. A newtype makes a wrapper with its own identity.

## Example

```rust
use std::fmt;

struct Words(Vec<String>);

impl fmt::Display for Words {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        formatter.write_str(&self.0.join(" "))
    }
}

fn main() {
    let words = Words(vec!["hot".into(), "tea".into()]);
    assert_eq!(words.to_string(), "hot tea");
}
```

## Practice

Create a UserId(u64) wrapper with Display formatting that prefixes the number with user-.

**Check your work.** Formatting UserId(23) yields user-23.

<details>
<summary>Hint</summary>

Implement Display for the wrapper and delegate the numeric formatting to its field.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/implementations.html#trait-implementation-coherence)

[Previous lesson](064-trait-objects.md) · [Study guide](../README.md) · [Next lesson](066-type-aliases.md)
