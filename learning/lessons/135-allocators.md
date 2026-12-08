# Allocator-aware collections

Allocator-aware containers let callers select where allocations come from. Rust 1.100 stabilized Allocator and constructors such as Vec::new_in and Box::new_in. System selects the system allocator explicitly.

## Example

```rust
use std::alloc::System;

fn main() {
    let mut items = Vec::new_in(System);
    items.extend([1, 2, 3]);
    assert_eq!(items.as_slice(), &[1, 2, 3]);
}
```

## Practice

Create a boxed String using System, and then a vector with explicit initial capacity using the same allocator.

**Check your work.** The box dereferences to "tea" and the vector can hold at least four elements before it needs to grow.

<details>
<summary>Hint</summary>

Use Box::new_in and Vec::with_capacity_in.

</details>

[Rust documentation](https://doc.rust-lang.org/std/alloc/trait.Allocator.html)

[Previous lesson](134-never-type.md) · [Study guide](../README.md) · [Next lesson](136-cfg-select.md)
