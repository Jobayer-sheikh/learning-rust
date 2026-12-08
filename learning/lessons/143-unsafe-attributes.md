# Unsafe attributes and external symbols

Attributes such as no_mangle, export_name, and link_section can impose safety conditions on the whole linked program. Rust 2024 requires them to be wrapped in unsafe(...). When exporting a symbol, choose a name whose contract and uniqueness you can guarantee.

## Example

```rust
// SAFETY: This standalone example defines the uniquely named exported symbol once.
#[unsafe(no_mangle)]
pub extern "C" fn rust_learning_example_value() -> u32 {
    7
}

fn main() {
    assert_eq!(rust_learning_example_value(), 7);
}
```

## Practice

Rename the exported symbol to another project-specific name using export_name. Keep the Rust function name and confirm the Rust call still works.

**Check your work.** The program still returns 7 through the function call.

<details>
<summary>Hint</summary>

Replace no_mangle with unsafe(export_name = "...") and update the safety comment.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/attributes.html)

[Previous lesson](142-zero-sized-types.md) · [Study guide](../README.md) · [Next lesson](144-packed-layout.md)
