# Editions and edition migration

An edition changes opt-in language rules while crates from different editions still interoperate. Set the edition in Cargo.toml. Cargo fix --edition assists in migrating an older crate before switching the manifest edition.

## Example

```rust
fn main() {
    let r#gen = 4;
    assert_eq!(r#gen, 4);
}
```

## Practice

Create a scratch package with --edition 2021. Set edition = "2024" afterward and test identifiers named gen with and without the raw prefix.

**Check your work.** Under edition 2024, r#gen compiles and an ordinary gen binding does not.

<details>
<summary>Hint</summary>

The r# prefix lets you use a keyword as an identifier where raw identifiers are allowed.

</details>

[Rust documentation](https://doc.rust-lang.org/edition-guide/)

[Previous lesson](092-profiles.md) · [Study guide](../README.md) · [Next lesson](094-box.md)
