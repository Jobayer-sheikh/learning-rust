# PhantomData, variance, and drop checking

PhantomData represents a type or lifetime relationship without storing a value. Its argument affects variance, auto traits, and what the compiler assumes about ownership during drop checking. Match the marker to the actual relationship represented by the type.

## Example

```rust
use std::marker::PhantomData;

struct Meters;

struct Length<Unit> {
    value: u32,
    unit: PhantomData<Unit>,
}

fn main() {
    let distance: Length<Meters> = Length {
        value: 3,
        unit: PhantomData,
    };
    assert_eq!(distance.value, 3);
}
```

## Practice

Add a second marker type for Celsius and construct a value using the same wrapper. Try passing it to a function accepting only Length<Meters>.

**Check your work.** A Celsius value is rejected by the meters-only API at compile time.

<details>
<summary>Hint</summary>

Define another marker type and set PhantomData's type through the wrapper annotation.

</details>

[Rust documentation](https://doc.rust-lang.org/std/marker/struct.PhantomData.html)

[Previous lesson](119-maybe-uninit.md) · [Study guide](../README.md) · [Next lesson](121-dynamically-sized-types.md)
