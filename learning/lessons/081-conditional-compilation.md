# Conditional compilation

The cfg attribute includes or excludes items before type checking. The cfg! macro evaluates to a boolean and leaves both surrounding branches subject to normal compilation. Conditions can check target properties and Cargo features.

## Example

```rust
#[cfg(target_pointer_width = "64")]
fn width() -> u32 {
    64
}

#[cfg(not(target_pointer_width = "64"))]
fn width() -> u32 {
    usize::BITS
}

fn main() {
    assert_eq!(width(), usize::BITS);
}
```

## Practice

Add variants of target_name for Windows and non-Windows targets using cfg.

**Check your work.** Exactly one definition compiles on your platform.

<details>
<summary>Hint</summary>

Use target_os = "windows" and not(target_os = "windows").

</details>

[Rust documentation](https://doc.rust-lang.org/reference/conditional-compilation.html)

[Previous lesson](080-attributes.md) · [Study guide](../README.md) · [Next lesson](082-declarative-macros.md)
