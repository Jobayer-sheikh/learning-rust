# Block labels

A labeled block can exit early with break 'label value without running a loop. Use the value as the block result just like a trailing expression.

## Example

```rust
fn main() {
    let scores = [10, 20];
    let value = 'read: {
        let Some(first) = scores.first() else {
            break 'read 0;
        };
        *first
    };
    assert_eq!(value, 10);
}
```

## Practice

Reject an empty slice and a slice whose first value is negative, then return its length for other slices.

**Check your work.** [] and [-1, 2] return None, while [1, 2] returns Some(2).

<details>
<summary>Hint</summary>

Use two early breaks within a labeled block.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/loop-expr.html#labeled-block-expressions)

[Previous lesson](124-variance.md) · [Study guide](../README.md) · [Next lesson](126-const-functions.md)
