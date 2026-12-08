# Cross-compilation and Cargo targets

A target triple describes the architecture and platform for a build. Rustup can install standard-library support for many targets. Native links and execution can also require an appropriate linker, system SDK, or runner.

## Example

```rust
fn main() {
    println!(
        "arch={} os={}",
        std::env::consts::ARCH,
        std::env::consts::OS
    );
}
```

## Practice

Run rustc -vV and copy the host triple. Run cargo check --target using that triple to practice explicit target selection.

**Check your work.** Cargo checks the scratch package for the same target as your normal host build.

<details>
<summary>Hint</summary>

Look for the host line in rustc -vV.

</details>

[Rust documentation](https://doc.rust-lang.org/cargo/commands/cargo-check.html)

[Previous lesson](131-sized-types.md) · [Study guide](../README.md) · [Next lesson](133-tcp.md)
