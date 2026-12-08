# Result

Result<T, E> represents success with Ok(T) and failure with Err(E). Matching lets callers handle both outcomes. Methods such as map and map_err transform one side.

## Example

```rust
fn main() {
    let parsed = "42".parse::<u16>();
    assert_eq!(parsed, Ok(42));
    assert!("tea".parse::<u16>().is_err());
}
```

## Practice

Parse two inputs and use map to double each successful value.

**Check your work.** "9" gives Ok(18) and "no" remains an error.

<details>
<summary>Hint</summary>

Call parse::<i32>().map with a closure.

</details>

[Rust documentation](https://doc.rust-lang.org/std/result/)

[Previous lesson](040-option.md) · [Study guide](../README.md) · [Next lesson](042-question-mark.md)
