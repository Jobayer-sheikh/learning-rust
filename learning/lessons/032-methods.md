# Methods and associated functions

An inherent impl adds methods and associated functions to a type. Methods take a receiver such as &self, &mut self, or self. An associated function such as new has no receiver and is called with ::.

## Example

```rust
struct Counter(u32);

impl Counter {
    fn new() -> Self {
        Self(0)
    }

    fn increment(&mut self) {
        self.0 += 1;
    }

    fn value(&self) -> u32 {
        self.0
    }
}

fn main() {
    let mut counter = Counter::new();
    counter.increment();
    assert_eq!(counter.value(), 1);
}
```

## Practice

Add a reset method and a consuming into_value method.

**Check your work.** After reset, into_value returns 0.

<details>
<summary>Hint</summary>

Use &mut self for reset and self for into_value.

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch05-03-method-syntax.html)

[Previous lesson](031-structs.md) · [Study guide](../README.md) · [Next lesson](033-enums.md)
