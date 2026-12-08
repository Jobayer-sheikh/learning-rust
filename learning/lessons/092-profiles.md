# Profiles and debug assertions

Cargo profiles control settings such as optimization, debug info, assertions, and panic behavior. Dev is the default for cargo run, while --release selects the release profile. Debug assertions depend on a profile setting.

## Example

```rust
fn main() {
    debug_assert_eq!(2 + 2, 4);
    println!("{}", cfg!(debug_assertions));
}
```

## Practice

Run in the default profile and with --release. Check the value printed by cfg!(debug_assertions).

**Check your work.** With untuned Cargo settings, the default displays true and release displays false.

<details>
<summary>Hint</summary>

Use cargo run --release for the second run.

</details>

[Rust documentation](https://doc.rust-lang.org/cargo/reference/profiles.html)

[Previous lesson](091-rustfmt-clippy.md) · [Study guide](../README.md) · [Next lesson](093-editions.md)
