# Borrow, AsRef, and AsMut

AsRef and AsMut express inexpensive conversions to references. Borrow additionally requires that comparison, equality, and hashing agree with the borrowed form when those traits are implemented. This supports looking up a borrowed str in a map with String keys.

## Example

```rust
use std::collections::HashMap;

fn bytes(text: impl AsRef<str>) -> usize {
    text.as_ref().len()
}

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("tea"), 2);
    assert_eq!(scores.get("tea"), Some(&2));
    assert_eq!(bytes(String::from("tea")), bytes("tea"));
}
```

## Practice

Write a generic function that accepts an owned String or &str and prints its first character if present.

**Check your work.** "tea" gives Some('t') and an empty input gives None.

<details>
<summary>Hint</summary>

Use input: impl AsRef<str> and as_ref().chars().next().

</details>

[Rust documentation](https://doc.rust-lang.org/std/convert/trait.AsRef.html)

[Previous lesson](139-generic-defaults.md) · [Study guide](../README.md) · [Next lesson](141-mem-replacement.md)
