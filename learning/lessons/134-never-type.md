# Never type in generic APIs

The never type ! is uninhabited. A Result<T, !> cannot contain Err with an actual value. Rust 1.100 stabilized broader use of ! in signatures and type arguments. A match over an uninhabited value requires no arms.

## Example

```rust
fn count() -> Result<u32, !> {
    Ok(7)
}

fn main() {
    let value = match count() {
        Ok(value) => value,
        Err(impossible) => match impossible {},
    };
    assert_eq!(value, 7);
}
```

## Practice

Write a function that returns Result<String, !> and extract its success value by matching both variants.

**Check your work.** The extracted value is "tea".

<details>
<summary>Hint</summary>

Use Err(impossible) => match impossible {}.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/never.html)

[Previous lesson](133-tcp.md) · [Study guide](../README.md) · [Next lesson](135-allocators.md)
