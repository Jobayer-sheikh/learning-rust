# HashMap and the entry API

HashMap<K, V> stores values by keys supporting Eq and Hash. Iteration order is unspecified. Entry looks up a key once and permits inserting a default and updating its value.

## Example

```rust
use std::collections::HashMap;

fn main() {
    let mut counts = HashMap::new();
    for word in ["rust", "tea", "rust"] {
        *counts.entry(word).or_insert(0) += 1;
    }
    assert_eq!(counts.get("rust"), Some(&2));
}
```

## Practice

Count the frequency of ["rust", "tea", "rust", "rice", "tea"].

**Check your work.** The counts are 2, 2, and 1 respectively.

<details>
<summary>Hint</summary>

Iterate and add one through entry(word).or_insert(0).

</details>

[Rust documentation](https://doc.rust-lang.org/std/collections/struct.HashMap.html)

[Previous lesson](046-strings.md) · [Study guide](../README.md) · [Next lesson](048-hash-set.md)
