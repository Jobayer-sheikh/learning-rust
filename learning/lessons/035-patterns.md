# Destructuring and bindings in patterns

Patterns can unpack tuples, structs, slices, and variants. Use _ to ignore one value, .. for eligible remaining fields or elements, @ to name a matched value, and an or-pattern to match alternatives.

## Example

```rust
fn first_small(values: &[u8]) -> Option<u8> {
    match values {
        [first @ 0..=3, ..] => Some(*first),
        _ => None,
    }
}

fn main() {
    assert_eq!(first_small(&[2, 9]), Some(2));
    assert_eq!(first_small(&[9, 2]), None);
}
```

## Practice

Match a slice starting with 0 or 1 and return that first element when there is at least one additional element.

**Check your work.** [1, 7] returns Some(1), while [2, 7] and [1] return None.

<details>
<summary>Hint</summary>

Use a slice pattern such as [first @ (0 | 1), _, ..].

</details>

[Rust documentation](https://doc.rust-lang.org/reference/patterns.html)

[Previous lesson](034-match.md) · [Study guide](../README.md) · [Next lesson](036-pattern-binding-modes.md)
