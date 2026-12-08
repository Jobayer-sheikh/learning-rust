# Memory replacement and partial moves

Mem::replace swaps a value into a mutable place and returns what was there. Mem::take replaces it with Default::default(). Moving one field from a struct can leave other fields usable, with restrictions for types that implement Drop.

## Example

```rust
struct Batch {
    name: String,
    items: Vec<u8>,
}

fn main() {
    let mut batch = Batch {
        name: String::from("sample"),
        items: vec![1, 2],
    };
    let items = std::mem::take(&mut batch.items);
    assert_eq!(items, [1, 2]);
    assert!(batch.items.is_empty());
    assert_eq!(batch.name, "sample");
}
```

## Practice

Return the contents of an Option<String> field through a method taking &mut self and leave None in its place.

**Check your work.** The first call returns Some("tea") and the second returns None.

<details>
<summary>Hint</summary>

Use the Option::take method, or std::mem::take on the field.

</details>

[Rust documentation](https://doc.rust-lang.org/std/mem/)

[Previous lesson](140-borrow-asref.md) · [Study guide](../README.md) · [Next lesson](142-zero-sized-types.md)
