# Procedural macros

A procedural macro transforms token streams at compile time. Derive, attribute, and function-like macros are the three forms. Authors place them in a separate proc-macro library crate. The example uses a built-in derive to show the caller's interface.

## Example

```rust
#[derive(Debug, PartialEq)]
struct Label(u32);

fn main() {
    let label = Label(4);
    assert_eq!(format!("{label:?}"), "Label(4)");
}
```

## Practice

Create a scratch library with [lib] proc-macro = true and add an identity function-like macro. Call it from a separate binary package using a path dependency.

**Check your work.** identity!(2 + 3) evaluates to 5 in the caller.

<details>
<summary>Hint</summary>

Use #[proc_macro] pub fn identity(input: proc_macro::TokenStream) -> proc_macro::TokenStream { input } in the library. Import the macro in the binary.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/procedural-macros.html)

[Previous lesson](083-macro-hygiene.md) · [Study guide](../README.md) · [Next lesson](085-dependencies.md)
