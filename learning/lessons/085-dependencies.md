# Cargo dependencies and lockfiles

Cargo accepts registry, path, and Git dependencies. The manifest states requested constraints and Cargo.lock records resolved versions. Prefer a local path dependency for this exercise so the package can build offline.

## Example

```rust
fn main() {
    println!("{} {}", env!("CARGO_PKG_NAME"), env!("CARGO_PKG_VERSION"));
}
```

## Practice

Create a sibling library named math_tools, expose double, and add math_tools = { path = "../math_tools" } under dependencies in the binary's manifest. Call it from main.

**Check your work.** math_tools::double(7) returns 14, and cargo tree lists the dependency.

<details>
<summary>Hint</summary>

Create the two packages in the same parent directory and make double public in the library.

</details>

[Rust documentation](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html)

[Previous lesson](084-procedural-macros.md) · [Study guide](../README.md) · [Next lesson](086-cargo-features.md)
