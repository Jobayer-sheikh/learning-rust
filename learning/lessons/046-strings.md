# Strings and UTF-8

String owns growable UTF-8 text and &str borrows text. len counts bytes. chars counts Unicode scalar values when consumed with count. A displayed grapheme can contain several scalar values.

## Example

```rust
fn main() {
    let mut text = String::from("café");
    text.push('!');
    assert_eq!(text.len(), 6);
    assert_eq!(text.chars().count(), 5);
    assert_eq!(text.get(3..5), Some("é"));
}
```

## Practice

Compare lengths for "é" and for "e\u{301}".

**Check your work.** The byte lengths are 2 and 3, and the scalar counts are 1 and 2.

<details>
<summary>Hint</summary>

Use len() and chars().count() on each string.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch08-02-strings.html)

[Previous lesson](045-vectors.md) · [Study guide](../README.md) · [Next lesson](047-hash-map.md)
