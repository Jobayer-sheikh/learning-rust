# Rustdoc and documentation tests

Doc comments use /// for the following item and //! for the enclosing module or crate. Rustdoc can build API documentation and run Rust code fences in docs as tests.

## Example

```rust
/// Doubles an unsigned number.
pub fn double(number: u32) -> u32 {
    number * 2
}

fn main() {
    assert_eq!(double(3), 6);
}
```

## Practice

Put double and its docs in src/lib.rs, declare the function public, and add a Rust code fence importing it using your scratch package name.

**Check your work.** cargo test --doc reports a passing documentation test and cargo doc documents double.

<details>
<summary>Hint</summary>

The example assertion is assert_eq!(double(3), 6).

</details>

[Rust documentation](https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html)

[Previous lesson](089-testing.md) · [Study guide](../README.md) · [Next lesson](091-rustfmt-clippy.md)
