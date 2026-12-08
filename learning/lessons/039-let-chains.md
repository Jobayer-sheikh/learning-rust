# Let chains

Rust 2024 allows let patterns and boolean conditions to be chained with && in if and while. Bindings from earlier successful links are visible to later links. Stable support begins at Rust 1.88.

## Example

```rust
fn main() {
    let input = Some("12");
    if let Some(text) = input
        && let Ok(number) = text.parse::<u32>()
        && number > 10
    {
        assert_eq!(number, 12);
    } else {
        panic!("expected a number above ten");
    }
}
```

## Practice

Return the first element of a slice only when it is within 1 through 10.

**Check your work.** [10, 20] yields Some(10), [11] and [] yield None.

<details>
<summary>Hint</summary>

Connect first() to a range check using a let chain.

</details>

[Rust documentation](https://doc.rust-lang.org/edition-guide/rust-2024/let-chains.html)

[Previous lesson](038-let-else.md) · [Study guide](../README.md) · [Next lesson](040-option.md)
