# Unsafe blocks and contracts

An unsafe block permits operations with safety conditions the compiler cannot verify. Other checks still apply. Keep blocks small and document the invariant at each call. Under Rust 2024 defaults, operations inside an unsafe function should still use an explicit unsafe block.

## Example

```rust
fn first(values: &[i32]) -> Option<i32> {
    if values.is_empty() {
        return None;
    }
    // SAFETY: The slice is nonempty, so index zero is in bounds.
    Some(unsafe { *values.get_unchecked(0) })
}

fn main() {
    assert_eq!(first(&[7, 9]), Some(7));
    assert_eq!(first(&[]), None);
}
```

## Practice

Remove the unsafe block and read the compiler error. Restore it and identify the bounds precondition in the comment.

**Check your work.** The compiler rejects the unchecked access outside unsafe. The restored example yields 7.

<details>
<summary>Hint</summary>

The successful first-element check ensures index zero exists. Compare with values.first().copied().

</details>

[Rust documentation](https://doc.rust-lang.org/reference/unsafe-keyword.html)

[Previous lesson](112-async-tasks.md) · [Study guide](../README.md) · [Next lesson](114-raw-pointers.md)
