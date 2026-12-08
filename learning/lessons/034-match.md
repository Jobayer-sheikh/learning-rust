# Match and guards

Match tests arms in order and must cover every possible value. A guard adds a boolean condition after the pattern. A guarded arm alone cannot establish exhaustiveness.

## Example

```rust
fn classify(value: i32) -> &'static str {
    match value {
        n if n < 0 => "negative",
        0 => "zero",
        _ => "positive",
    }
}

fn main() {
    assert_eq!(classify(-3), "negative");
    assert_eq!(classify(0), "zero");
    assert_eq!(classify(4), "positive");
}
```

## Practice

Classify signed integers as negative, zero, small positive from 1 through 9, or large positive.

**Check your work.** -1, 0, 9, and 10 land in different categories.

<details>
<summary>Hint</summary>

Try a guard for negatives, a literal for zero, an inclusive range, and a fallback.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/match-expr.html)

[Previous lesson](033-enums.md) · [Study guide](../README.md) · [Next lesson](035-patterns.md)
