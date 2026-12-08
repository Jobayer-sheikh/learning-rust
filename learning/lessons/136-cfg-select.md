# Conditional selection with cfg_select

The cfg_select macro expands the first branch with a true configuration predicate. Use a final underscore branch for unmatched configurations.

## Example

```rust
fn main() {
    let family = cfg_select! {
        windows => "Windows",
        _ => "Other",
    };
    assert_eq!(family == "Windows", cfg!(windows));
}
```

## Practice

Add a specific branch for Unix targets before the fallback, then check your selected label.

**Check your work.** On macOS and Linux it reports the Unix label. On Windows it reports Windows.

<details>
<summary>Hint</summary>

Order the branches by which predicate should win when several are true.

</details>

[Rust documentation](https://doc.rust-lang.org/std/macro.cfg_select.html)

[Previous lesson](135-allocators.md) · [Study guide](../README.md) · [Next lesson](137-c-variadic-functions.md)
