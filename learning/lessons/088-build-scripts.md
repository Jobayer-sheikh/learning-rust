# Build scripts

Cargo runs build.rs before building the package. Use cargo::rerun-if-changed to declare an input and use OUT_DIR for generated files. A build script can supply a compile-time variable with cargo::rustc-env.

## Example

```rust
fn main() {
    let label = option_env!("LESSON_LABEL").unwrap_or("default");
    println!("{label}");
}
```

## Practice

At your scratch package root create build.rs containing fn main() { println!("cargo::rustc-env=LESSON_LABEL=rust"); println!("cargo::rerun-if-changed=build.rs"); }. Run the example again.

**Check your work.** Before the script the output is default, and with it the output is rust.

<details>
<summary>Hint</summary>

Keep build.rs next to Cargo.toml and use option_env! to read optional compile-time values.

</details>

[Rust documentation](https://doc.rust-lang.org/cargo/reference/build-scripts.html)

[Previous lesson](087-workspaces.md) · [Study guide](../README.md) · [Next lesson](089-testing.md)
