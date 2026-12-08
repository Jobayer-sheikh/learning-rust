# Associated types

An associated type is selected by a particular trait implementation. A bound can constrain it using syntax like Source<Item = u32>. Iterator::Item is a standard example.

## Example

```rust
trait Source {
    type Item;

    fn read(&self) -> Self::Item;
}

struct Number;

impl Source for Number {
    type Item = u32;

    fn read(&self) -> u32 {
        42
    }
}

fn main() {
    assert_eq!(Number.read(), 42);
}
```

## Practice

Implement Source for a type that produces a String. Add a generic function that accepts only sources with Item = String.

**Check your work.** The new function accepts the string source and rejects Number at compile time.

<details>
<summary>Hint</summary>

Use the bound S: Source<Item = String>.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/associated-items.html)

[Previous lesson](059-trait-bounds.md) · [Study guide](../README.md) · [Next lesson](061-generic-associated-types.md)
