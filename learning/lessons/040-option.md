# Option

Option<T> represents a present value as Some(T) or absence as None. Use map to transform a present value, and_then to combine optional steps, and unwrap_or to supply a fallback.

## Example

```rust
fn main() {
    let values = [5, 7];
    assert_eq!(values.first().map(|value| value * 2), Some(10));
    assert_eq!(values.get(4).copied().unwrap_or(0), 0);
}
```

## Practice

Read the second array value as an optional number, double it, and default to zero when missing.

**Check your work.** [4, 7] gives 14 and [4] gives 0.

<details>
<summary>Hint</summary>

Use get(1), then map and unwrap_or.

</details>

[Rust documentation](https://doc.rust-lang.org/std/option/)

[Previous lesson](039-let-chains.md) · [Study guide](../README.md) · [Next lesson](041-result.md)
