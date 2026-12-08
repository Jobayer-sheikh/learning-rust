# Cargo workspaces

A workspace manages multiple member packages together and shares a lockfile and target directory by default. A virtual workspace manifest contains [workspace] or other workspace-level settings without a root [package].

## Example

```rust
fn main() {
    println!("{}", env!("CARGO_PKG_NAME"));
}
```

## Practice

Create sibling packages app and math_tools underneath a scratch workspace root. Add a root manifest with [workspace], members = ["app", "math_tools"], and resolver = "3". Give app a path dependency on math_tools.

**Check your work.** cargo check --workspace succeeds and cargo run -p app builds and runs app.

<details>
<summary>Hint</summary>

Put this example in app/src/main.rs to see the package name.

</details>

[Rust documentation](https://doc.rust-lang.org/cargo/reference/workspaces.html)

[Previous lesson](086-cargo-features.md) · [Study guide](../README.md) · [Next lesson](088-build-scripts.md)
