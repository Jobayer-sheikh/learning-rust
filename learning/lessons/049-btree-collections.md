# Ordered maps and sets

BTreeMap and BTreeSet keep keys ordered using Ord. Ordered iteration and range queries are useful when sorted results are part of the task.

## Example

```rust
use std::collections::{BTreeMap, BTreeSet};

fn main() {
    let map = BTreeMap::from([(3, "c"), (1, "a"), (2, "b")]);
    assert_eq!(
        map.range(2..).map(|(key, _)| *key).collect::<Vec<_>>(),
        [2, 3]
    );
    let set = BTreeSet::from([3, 1, 3]);
    assert_eq!(set.into_iter().collect::<Vec<_>>(), [1, 3]);
}
```

## Practice

Count several names in a BTreeMap and retrieve only keys in an inclusive alphabetic range.

**Check your work.** For "Ada", "Bea", and "Cleo", the range "Ada" through "Bea" yields those first two names in order.

<details>
<summary>Hint</summary>

Use range("Ada"..="Bea") on a map with &str keys.

</details>

[Rust documentation](https://doc.rust-lang.org/std/collections/struct.BTreeMap.html)

[Previous lesson](048-hash-set.md) · [Study guide](../README.md) · [Next lesson](050-queues-and-heaps.md)
