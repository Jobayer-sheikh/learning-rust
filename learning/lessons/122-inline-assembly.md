# Inline assembly

Asm! inserts target-specific assembly. Constraints and options describe register and memory effects to the compiler. This example uses an empty template on supported desktop targets to practice syntax without changing machine state.

## Example

```rust
fn main() {
    #[cfg(any(target_arch = "aarch64", target_arch = "x86", target_arch = "x86_64"))]
    // SAFETY: The empty template executes no instructions and has no effects.
    unsafe {
        core::arch::asm!("", options(nomem, nostack, preserves_flags));
    }

    println!("{}", std::env::consts::ARCH);
}
```

## Practice

Use cfg!(target_arch = "aarch64") to print whether you are running on that target. Identify which options let the empty template omit memory accesses and stack use.

**Check your work.** A supported build prints the architecture string and completes without any assembly effects.

<details>
<summary>Hint</summary>

Read what nomem, nostack, and preserves_flags promise before using them on real instructions.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/inline-assembly.html)

[Previous lesson](121-dynamically-sized-types.md) · [Study guide](../README.md) · [Next lesson](123-no-std.md)
