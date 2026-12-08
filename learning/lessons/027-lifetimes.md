# Explicit lifetimes

A lifetime annotation describes a relationship between valid borrows. Here the returned reference is valid for a lifetime shared by the two inputs.

## Example

```rust
fn longer<'a>(left: &'a str, right: &'a str) -> &'a str {
    if left.len() >= right.len() {
        left
    } else {
        right
    }
}

fn main() {
    let left = String::from("tea");
    let right = String::from("coffee");
    assert_eq!(longer(&left, &right), "coffee");
}
```

## Practice

Write a function that always returns its left input. Use the result after a short-lived right input goes out of scope.

**Check your work.** The result remains usable while left is still valid.

<details>
<summary>Hint</summary>

Tie the output lifetime to the left input only.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

[Previous lesson](026-slices.md) · [Study guide](../README.md) · [Next lesson](028-lifetime-elision.md)
