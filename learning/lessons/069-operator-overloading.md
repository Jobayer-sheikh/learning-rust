# Operator overloading

Selected operators call trait methods such as Add::add. Define the output type explicitly. Preserve the usual meaning of the operator in your domain.

## Example

```rust
use std::ops::Add;

#[derive(Debug, PartialEq, Eq)]
struct Steps(i32);

impl Add for Steps {
    type Output = Self;

    fn add(self, rhs: Self) -> Self {
        Self(self.0 + rhs.0)
    }
}

fn main() {
    assert_eq!(Steps(2) + Steps(3), Steps(5));
}
```

## Practice

Implement Sub for Steps and make 8 steps minus 3 steps yield 5 steps.

**Check your work.** Your assertion compares Steps(8) - Steps(3) with Steps(5).

<details>
<summary>Hint</summary>

Use std::ops::Sub and implement fn sub.

</details>

[Rust documentation](https://doc.rust-lang.org/std/ops/)

[Previous lesson](068-from-try-from.md) · [Study guide](../README.md) · [Next lesson](070-closures.md)
