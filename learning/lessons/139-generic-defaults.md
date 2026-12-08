# Generic defaults and default trait parameters

A default generic type parameter makes a common argument optional where the type is specified. The type can still be parameterized explicitly. Standard traits such as Add use a default right-hand-side type of Self.

## Example

```rust
struct Slot<T = u32>(T);

fn main() {
    let number: Slot = Slot(7);
    let text: Slot<&str> = Slot("tea");
    assert_eq!(number.0, 7);
    assert_eq!(text.0, "tea");
}
```

## Practice

Create both a Slot with the default type and a Slot<String>. Try explicitly annotating a String slot as Slot and observe the mismatch.

**Check your work.** Explicit Slot means Slot<u32>. Slot<String> stores text.

<details>
<summary>Hint</summary>

Use let number: Slot and let text: Slot<String> to compare.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/generics.html)

[Previous lesson](138-turbofish.md) · [Study guide](../README.md) · [Next lesson](140-borrow-asref.md)
