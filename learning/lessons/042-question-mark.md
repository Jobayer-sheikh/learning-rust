# Error propagation with the question mark operator

On Result, ? extracts Ok or returns early with an error converted to the enclosing error type when needed. On Option, it extracts Some or returns None.

## Example

```rust
use std::num::ParseIntError;

fn add_one(text: &str) -> Result<i32, ParseIntError> {
    let number = text.parse::<i32>()?;
    Ok(number + 1)
}

fn main() {
    assert_eq!(add_one("7"), Ok(8));
    assert!(add_one("tea").is_err());
}
```

## Practice

Parse two strings in one function and multiply their numbers. Propagate either parse failure with ?.

**Check your work.** "3", "4" produces Ok(12). A non-number in either position produces Err.

<details>
<summary>Hint</summary>

Keep the return type Result<i32, ParseIntError> and use Ok around the product.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html)

[Previous lesson](041-result.md) · [Study guide](../README.md) · [Next lesson](043-custom-errors.md)
