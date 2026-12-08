# Shared references

A shared borrow `&T` lets code read borrowed data while the owner retains it. Shared borrows can overlap, and the compiler tracks where references are used.

## Example

```rust
fn main() {
    let name = String::from("Ferris");
    let borrowed = &name;
    assert_eq!(borrowed.len(), 6);
    assert_eq!(name, "Ferris");
}
```

## Practice

Borrow name twice, use both references, and print the owned string afterward.

**Check your work.** All three print Ferris.

<details>
<summary>Hint</summary>

Use &name for each borrow.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

[Previous lesson](023-copy-clone.md) · [Study guide](../README.md) · [Next lesson](025-mutable-references.md)
