# Let else

Let else binds values for the rest of the enclosing scope when its pattern succeeds. The else block must diverge by returning, breaking, continuing, or panicking.

## Example

```rust
fn first_letter(text: &str) -> char {
    let Some(letter) = text.chars().next() else {
        return '?';
    };
    letter
}

fn main() {
    assert_eq!(first_letter("rust"), 'r');
    assert_eq!(first_letter(""), '?');
}
```

## Practice

Parse a string as a number with let Ok(number) and return zero on failure.

**Check your work.** "12" returns 12 and "abc" returns 0.

<details>
<summary>Hint</summary>

Call parse::<u32>() on the input.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/statements.html#let-statements)

[Previous lesson](037-if-let-while-let.md) · [Study guide](../README.md) · [Next lesson](039-let-chains.md)
