# Sized types and recursive layout

Sized means the compiler knows the type's size at compile time. An unboxed recursive field would require infinite size. References, Box, or indices can introduce the indirection needed to store recursive structures.

## Example

```rust
struct Node {
    value: u8,
    next: Option<Box<Node>>,
}

fn main() {
    let list = Node {
        value: 2,
        next: Some(Box::new(Node {
            value: 3,
            next: None,
        })),
    };
    assert_eq!(list.value + list.next.as_ref().unwrap().value, 5);
}
```

## Practice

Replace the Box in a linked representation with indices into a Vec. Represent two nodes and follow one link.

**Check your work.** The first node finds the second node's value.

<details>
<summary>Hint</summary>

Use Option<usize> for the next index, and Vec::get for bounds checking.

</details>

[Rust documentation](https://doc.rust-lang.org/std/marker/trait.Sized.html)

[Previous lesson](130-trait-upcasting.md) · [Study guide](../README.md) · [Next lesson](132-targets.md)
