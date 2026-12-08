# Type aliases

A type alias gives an existing type another name. It preserves the type's identity and trait implementations. Use a distinct wrapper struct when values should not be interchangeable.

## Example

```rust
type Point = (i32, i32);
type NamedPoint = (&'static str, Point);

fn main() {
    let place: NamedPoint = ("origin", (0, 0));
    let coordinates: (i32, i32) = place.1;
    assert_eq!(coordinates, (0, 0));
}
```

## Practice

Create an alias for Result<T, std::io::Error> and return it from a function.

**Check your work.** The function returns Ok(3) and callers can treat it as the underlying Result.

<details>
<summary>Hint</summary>

Declare type IoResult<T> with one generic parameter.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/type-aliases.html)

[Previous lesson](065-coherence-and-newtypes.md) · [Study guide](../README.md) · [Next lesson](067-derive.md)
