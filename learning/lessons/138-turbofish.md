# Turbofish and explicit generic arguments

Use ::<...> to supply generic arguments in expression paths. This is useful when surrounding code gives the compiler too little information. In a type annotation, write the generic arguments directly after the type name.

## Example

```rust
fn main() {
    let parsed = "42".parse::<u32>().unwrap();
    let digits = (0..3).collect::<Vec<_>>();
    assert_eq!(parsed, 42);
    assert_eq!(digits, [0, 1, 2]);
}
```

## Practice

Parse the same input as u16 and f32 using explicit generic arguments, then compare their values with separately annotated variables.

**Check your work.** Both conversions accept "42" and produce the expected numeric types.

<details>
<summary>Hint</summary>

Call "42".parse::<u16>() and "42".parse::<f32>().

</details>

[Rust documentation](https://doc.rust-lang.org/reference/paths.html)

[Previous lesson](137-c-variadic-functions.md) · [Study guide](../README.md) · [Next lesson](139-generic-defaults.md)
