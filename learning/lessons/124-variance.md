# Type subtyping and variance

Variance describes whether a subtype relationship can pass through a type constructor. Shared references are covariant in the referenced type and lifetime. Mutable references are invariant in the referenced type, preventing replacement with a value borrowing data for too short a lifetime.

## Example

```rust
fn shorten<'a>(value: &'static str, _: &'a str) -> &'a str {
    value
}

fn main() {
    let local = String::from("shorter lifetime");
    assert_eq!(shorten("static text", &local), "static text");
}
```

## Practice

Try overwriting a &mut &'static str with a reference to a local String. Read the lifetime error, then use a static string literal instead.

**Check your work.** The local borrow is rejected and the static replacement compiles.

<details>
<summary>Hint</summary>

Declare the outer binding as &'static str, take a mutable reference to it, and assign through that reference.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/subtyping.html)

[Previous lesson](123-no-std.md) · [Study guide](../README.md) · [Next lesson](125-block-labels.md)
