# Cargo basics

A package has a Cargo.toml manifest. Cargo recognizes src/main.rs as a binary target. Use cargo check for fast feedback and cargo run to build and launch it.

## Example

```rust
fn main() {
    println!("Package: {}", env!("CARGO_PKG_NAME"));
}
```

## Practice

Run cargo check, cargo build, and cargo run in your scratch package using this example.

**Check your work.** Only cargo run prints the package name.

<details>
<summary>Hint</summary>

Cargo supplies CARGO_PKG_NAME to the compiler. Run this example through Cargo.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html)

[Previous lesson](001-hello-rust.md) · [Study guide](../README.md) · [Next lesson](003-diagnostics.md)
