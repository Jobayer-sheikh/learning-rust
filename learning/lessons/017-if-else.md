# If and else

An if condition is a bool. Branches that produce values must agree on a type.

## Example

```rust
fn main() {
    let temperature = 32;
    let label = if temperature >= 30 { "hot" } else { "mild" };
    assert_eq!(label, "hot");
}
```

## Practice

Add a cold category for temperatures below 15.

**Check your work.** 14 is cold, 15 is mild, and 30 is hot.

<details>
<summary>Hint</summary>

Add an else if branch before the fallback.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/if-expr.html)

[Previous lesson](016-ranges.md) · [Study guide](../README.md) · [Next lesson](018-loop-break-labels.md)
