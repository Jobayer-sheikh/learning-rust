# Advanced trait bounds and fully qualified syntax

A higher-ranked bound such as for<'a> requires a relationship to hold for every lifetime 'a. Fully qualified syntax <Type as Trait>::method resolves ambiguity when several traits name the same item.

## Example

```rust
fn apply_to_local<F>(transform: F) -> usize
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    let local = String::from("  tea  ");
    transform(&local).len()
}

fn main() {
    assert_eq!(apply_to_local(str::trim), 3);
}
```

## Practice

Add a second trait with a method named label, then call both traits' methods on the same type.

**Check your work.** The calls can return two distinct labels without ambiguity.

<details>
<summary>Hint</summary>

Use <Item as First>::label and <Item as Second>::label.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/trait-bounds.html)

[Previous lesson](074-custom-iterators.md) · [Study guide](../README.md) · [Next lesson](076-precise-capture.md)
