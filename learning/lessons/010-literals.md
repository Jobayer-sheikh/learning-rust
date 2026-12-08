# Characters, bytes, and literals

A `char` is one Unicode scalar value. Byte literals have type `u8`. Byte strings borrow arrays of bytes. Raw string literals preserve backslashes and may use hashes around the quotes.

## Example

```rust
fn main() {
    assert_eq!('é'.len_utf8(), 2);
    assert_eq!(b'A', 65_u8);
    assert_eq!(b"GET"[0], b'G');
    assert_eq!(r"a\b", "a\\b");
}
```

## Practice

Compare the UTF-8 lengths of 'A' and '🦀', then print the numeric value of b'0'.

**Check your work.** The lengths are 1 and 4. The byte value is 48.

<details>
<summary>Hint</summary>

Use len_utf8() for characters and display formatting for the byte.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/expressions/literal-expr.html)

[Previous lesson](009-booleans.md) · [Study guide](../README.md) · [Next lesson](011-tuples.md)
