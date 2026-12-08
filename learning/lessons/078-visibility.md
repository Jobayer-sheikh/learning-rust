# Visibility and privacy

Items are private by default. Pub exposes an item to reachable external code. Pub(crate), pub(super), and pub(in path) restrict visibility. Struct fields can have different visibility from their type.

## Example

```rust
mod auth {
    pub struct Token(u32);

    impl Token {
        pub fn new(value: u32) -> Self {
            Self(value)
        }

        pub fn value(&self) -> u32 {
            self.0
        }
    }
}

fn main() {
    assert_eq!(auth::Token::new(7).value(), 7);
}
```

## Practice

Change Token to a named-field struct and keep its data private. Verify main can construct it through new and cannot read the field directly.

**Check your work.** The accessor works and direct field access fails to compile.

<details>
<summary>Hint</summary>

Place pub on the accessor and leave the field unmarked.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

[Previous lesson](077-packages-and-modules.md) · [Study guide](../README.md) · [Next lesson](079-imports-and-reexports.md)
