# Paths, use, and re-exports

Paths can start with crate, self, or super. A use declaration brings names into scope. Pub use makes a name reachable through another public path. Use as to rename an import.

## Example

```rust
mod api {
    mod inner {
        pub fn calculate(value: u32) -> u32 {
            value * value
        }
    }

    pub use self::inner::calculate;
}

use crate::api::calculate;

fn main() {
    assert_eq!(calculate(5), 25);
}
```

## Practice

Rename calculate to square at the public boundary while leaving the implementation function named calculate.

**Check your work.** api::square(5) returns 25.

<details>
<summary>Hint</summary>

Use pub use self::inner::calculate as square.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/items/use-declarations.html)

[Previous lesson](078-visibility.md) · [Study guide](../README.md) · [Next lesson](080-attributes.md)
