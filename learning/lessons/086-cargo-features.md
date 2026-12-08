# Cargo features

Features are named switches for additive capabilities. Use cfg(feature = "...") to gate code and declare names under [features]. Dependency graphs can enable features through several paths.

## Example

```rust
fn main() {
    let mode = if cfg!(feature = "fancy") {
        "fancy"
    } else {
        "plain"
    };
    println!("{mode}");
}
```

## Practice

Add [features] with fancy = [] to your scratch manifest. Run cargo run and cargo run --features fancy.

**Check your work.** The first prints plain and the second prints fancy.

<details>
<summary>Hint</summary>

Run Cargo from the same package whose manifest lists the feature.

</details>

[Rust documentation](https://doc.rust-lang.org/cargo/reference/features.html)

[Previous lesson](085-dependencies.md) · [Study guide](../README.md) · [Next lesson](087-workspaces.md)
