# Formatting

`println!` writes a formatted line and `format!` builds a String. `{}` uses Display and `{:?}` uses Debug. Format options control width, padding, and precision.

## Example

```rust
fn main() {
    let amount = 7.5;
    assert_eq!(format!("{amount:06.2}"), "007.50");
    assert_eq!(format!("{:?}", [1, 2]), "[1, 2]");
}
```

## Practice

Format 42 as a six-digit zero-padded number prefixed with INV-.

**Check your work.** The result reads INV-000042.

<details>
<summary>Hint</summary>

Use :06 inside the number's placeholder.

</details>

[Rust documentation](https://doc.rust-lang.org/std/fmt/)

[Previous lesson](020-type-inference-and-coercion.md) · [Study guide](../README.md) · [Next lesson](022-ownership.md)
