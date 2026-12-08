# Structs

Named-field structs group related fields. Tuple structs give positional fields a distinct named type. Unit structs carry no field data. Functional update syntax fills remaining fields from another value and can move its non-Copy fields.

## Example

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let base = Rectangle {
        width: 3,
        height: 4,
    };
    let updated = Rectangle { width: 5, ..base };
    assert_eq!(updated.width * updated.height, 20);
}
```

## Practice

Create a rectangle with width and height, then build a wider rectangle using struct update syntax.

**Check your work.** Starting with 3 by 4, the new rectangle is 6 by 4.

<details>
<summary>Hint</summary>

Write Rectangle { width: 6, ..original }.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/structs.html)

[Previous lesson](030-drop.md) · [Study guide](../README.md) · [Next lesson](032-methods.md)
