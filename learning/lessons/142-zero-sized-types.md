# Zero-sized and marker types

Some Rust types occupy zero bytes, including unit and many unit structs. They can still carry type information, implement traits, and participate in generic APIs. Size and alignment are distinct properties.

## Example

```rust
struct Ready;

fn main() {
    assert_eq!(std::mem::size_of::<Ready>(), 0);
    let states = [Ready, Ready, Ready];
    assert_eq!(states.len(), 3);
}
```

## Practice

Make separate Open and Closed unit structs for a state machine. Allow close on Door<Open> and return Door<Closed>.

**Check your work.** A closed door cannot call close again because no such method exists for its type.

<details>
<summary>Hint</summary>

Create separate impl blocks for the relevant states and use a generic field or PhantomData.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/type-layout.html)

[Previous lesson](141-mem-replacement.md) · [Study guide](../README.md) · [Next lesson](143-unsafe-attributes.md)
