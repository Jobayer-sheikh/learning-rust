# Packages, crates, and modules

A package is Cargo's unit of distribution. A crate is a compilation unit with a root such as src/main.rs or src/lib.rs. A module organizes items inside a crate and may be defined inline or loaded from a file.

## Example

```rust
mod math {
    pub fn square(number: u32) -> u32 {
        number * number
    }
}

fn main() {
    assert_eq!(math::square(4), 16);
}
```

## Practice

Move math into src/math.rs and replace the inline body with mod math;.

**Check your work.** The assertion still passes. Both files are in the scratch package's src directory.

<details>
<summary>Hint</summary>

Put just the former module contents in math.rs.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html)

[Previous lesson](076-precise-capture.md) · [Study guide](../README.md) · [Next lesson](078-visibility.md)
