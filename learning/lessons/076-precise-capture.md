# Precise capture and opaque return lifetimes

Return-position impl Trait can capture generic parameters. Rust 2024 captures in-scope lifetimes by default where precise capturing does not apply. A use<...> bound can narrow what the opaque type may capture.

## Example

```rust
fn words<'a>(data: &'a str, _label: &str) -> impl Iterator<Item = &'a str> + use<'a> {
    data.split_whitespace()
}

fn main() {
    let items;
    {
        let label = String::from("example");
        items = words("red blue", &label);
    }
    assert_eq!(items.collect::<Vec<_>>(), ["red", "blue"]);
}
```

## Practice

Remove use<'a>, then try to consume the iterator after an inner-scope label is dropped. Restore it and compare the compiler behavior.

**Check your work.** With use<'a>, the iterator can outlive the label.

<details>
<summary>Hint</summary>

Declare an explicitly separate lifetime for the data returned through the iterator.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/impl-trait.html#precise-capturing)

[Previous lesson](075-advanced-trait-bounds.md) · [Study guide](../README.md) · [Next lesson](077-packages-and-modules.md)
