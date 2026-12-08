# Trait bounds and where clauses

Bounds specify which operations a generic parameter supports. A where clause keeps longer bounds readable. Supertraits require implementations to satisfy other traits as well.

## Example

```rust
use std::fmt::Display;

fn label<T>(value: T) -> String
where
    T: Display + Copy,
{
    format!("{value}, {value}")
}

fn main() {
    assert_eq!(label(7), "7, 7");
}
```

## Practice

Write max_label<T> that selects the larger of two values and formats it.

**Check your work.** For 2 and 5, it returns "5". For "tea" and "rice", it returns "tea".

<details>
<summary>Hint</summary>

Require Ord and Display in a where clause.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/trait-bounds.html)

[Previous lesson](058-traits.md) · [Study guide](../README.md) · [Next lesson](060-associated-types.md)
