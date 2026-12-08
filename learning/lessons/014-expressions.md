# Expressions, statements, and blocks

A block can contain statements and end with a value-producing expression. Adding a semicolon to the final expression discards that value, so the block yields the unit value.

## Example

```rust
fn main() {
    let area = {
        let width = 3;
        let height = 4;
        width * height
    };
    assert_eq!(area, 12);
}
```

## Practice

Add a semicolon after width * height and read the error. Restore the expression and add a block that doubles the area.

**Check your work.** The two blocks produce 12 and 24.

<details>
<summary>Hint</summary>

Leave each block's result expression without a trailing semicolon.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/block-expr.html)

[Previous lesson](013-functions.md) · [Study guide](../README.md) · [Next lesson](015-operators.md)
