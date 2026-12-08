# Mutable references and reborrowing

`&mut T` provides exclusive access for the duration of its borrow. Temporarily borrowing through an existing mutable reference is a reborrow. The original reference becomes usable again after that reborrow ends.

## Example

```rust
fn increment(value: &mut i32) {
    *value += 1;
}

fn main() {
    let mut number = 3;
    let reference = &mut number;
    increment(&mut *reference);
    *reference += 2;
    assert_eq!(number, 6);
}
```

## Practice

Create two overlapping mutable references to one integer and use both. Read the error, then make the borrows sequential.

**Check your work.** The corrected program increments the integer twice.

<details>
<summary>Hint</summary>

Complete all uses of the first reference before creating the second.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)

[Previous lesson](024-shared-references.md) · [Study guide](../README.md) · [Next lesson](026-slices.md)
