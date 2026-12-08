# Static items

A `static` represents an allocation with a fixed address and a program-long lifetime. Its initializer is evaluated at compile time.

## Example

```rust
static LEVELS: [u8; 3] = [1, 3, 5];

fn levels() -> &'static [u8] {
    &LEVELS
}

fn main() {
    assert!(std::ptr::eq(levels(), levels()));
}
```

## Practice

Write an accessor returning a shared reference to the middle level.

**Check your work.** Its return type is &'static u8 and the referenced value is 3.

<details>
<summary>Hint</summary>

Borrow the indexed element of LEVELS.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/static-items.html)

[Previous lesson](005-constants.md) · [Study guide](../README.md) · [Next lesson](007-integers.md)
