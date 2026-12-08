# Copy and Clone

Copy allows duplication implicitly on use by value and is restricted to eligible types. Clone explicitly duplicates a value according to its type's rules. Cloning a String copies its text, while cloning an Rc shares its allocation.

## Example

```rust
fn main() {
    let a = 7_u32;
    let b = a;
    assert_eq!((a, b), (7, 7));

    let first = String::from("tea");
    let mut second = first.clone();
    second.push_str(" time");
    assert_eq!(first, "tea");
    assert_eq!(second, "tea time");
}
```

## Practice

Create a point with two i32 fields and derive Clone and Copy. Assign it to a second binding and use both.

**Check your work.** Both points have the original coordinates.

<details>
<summary>Hint</summary>

Place #[derive(Clone, Copy)] above the struct.

</details>

[Rust documentation](https://doc.rust-lang.org/std/marker/trait.Copy.html)

[Previous lesson](022-ownership.md) · [Study guide](../README.md) · [Next lesson](024-shared-references.md)
