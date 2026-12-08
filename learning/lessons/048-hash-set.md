# HashSet

A HashSet stores unique elements supporting Eq and Hash. Use contains for membership and set operations to express intersection, union, or difference.

## Example

```rust
use std::collections::HashSet;

fn main() {
    let set = HashSet::from(["tea", "rice", "tea"]);
    assert_eq!(set.len(), 2);
    assert!(set.contains("rice"));
}
```

## Practice

Find the words occurring in both ["tea", "rice"] and ["tea", "milk"].

**Check your work.** The result contains only "tea".

<details>
<summary>Hint</summary>

Collect the values from intersection, or check its count and membership.

</details>

[Rust documentation](https://doc.rust-lang.org/std/collections/struct.HashSet.html)

[Previous lesson](047-hash-map.md) · [Study guide](../README.md) · [Next lesson](049-btree-collections.md)
