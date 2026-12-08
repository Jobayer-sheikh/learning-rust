# Nightly and feature gates

An unstable Rust feature can require a nightly compiler and a crate attribute such as #![feature(feature_name)]. Cargo feature switches configure a package and are independent of compiler feature gates. Check the tracking issue before choosing an unstable feature because its API can change or be removed.

## Example

```rust
fn main() -> std::io::Result<()> {
    let version = std::process::Command::new("rustc")
        .arg("--version")
        .output()?;
    assert!(version.status.success());
    print!("{}", String::from_utf8_lossy(&version.stdout));
    Ok(())
}
```

## Practice

Look up one language feature in the Unstable Book. Write down its gate name, tracking issue, and one stable technique you could use to express a similar idea.

**Check your work.** You can explain why a Cargo --features flag does not unlock the compiler feature.

<details>
<summary>Hint</summary>

The example reports the compiler version supplied by your active toolchain and runs on stable.

</details>

[Rust documentation](https://doc.rust-lang.org/nightly/unstable-book/)

[Previous lesson](149-drop-guard.md) · [Study guide](../README.md) · [Practice projects](../projects/01-temperature-converter.md)
