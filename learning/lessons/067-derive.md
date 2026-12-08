# Derive and common value traits

Derive generates trait implementations when a derive macro supports the type and its fields meet the requirements. Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord, and Default are commonly derived. A HashMap key needs consistent Eq and Hash behavior.

## Example

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let point = Point { x: 3, y: 4 };
    assert_eq!(point, point.clone());
}
```

## Practice

Derive PartialOrd and Ord, then sort an array of points.

**Check your work.** (1, 9) precedes (2, 0).

<details>
<summary>Hint</summary>

Derived struct order compares fields in their declaration order.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/attributes/derive.html)

[Previous lesson](066-type-aliases.md) · [Study guide](../README.md) · [Next lesson](068-from-try-from.md)
