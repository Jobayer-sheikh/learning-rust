# Trait objects and dynamic dispatch

A trait object such as &dyn Area or Box<dyn Area> hides concrete implementors and dispatches method calls at runtime. The trait must support dynamic dispatch. Generic type methods are generally unavailable through a trait object.

## Example

```rust
trait Area {
    fn area(&self) -> u32;
}

struct Square(u32);

impl Area for Square {
    fn area(&self) -> u32 {
        self.0 * self.0
    }
}

fn main() {
    let shapes: Vec<Box<dyn Area>> = vec![Box::new(Square(3))];
    assert_eq!(shapes.iter().map(|shape| shape.area()).sum::<u32>(), 9);
}
```

## Practice

Add a rectangle to the same vector alongside a square and sum their areas.

**Check your work.** A 3 by 4 rectangle and a square with side 3 total 21.

<details>
<summary>Hint</summary>

Implement Area for Rectangle and box it as the second element.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/types/trait-object.html)

[Previous lesson](063-impl-trait.md) · [Study guide](../README.md) · [Next lesson](065-coherence-and-newtypes.md)
