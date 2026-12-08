# Arguments and environment

Use std::env::args for Unicode command-line arguments and args_os when platform-native strings matter. The first item normally identifies the invoked program. For cargo run pass program arguments after --.

## Example

```rust
fn main() {
    if let Some(name) = std::env::args().nth(1) {
        println!("{name}");
    }
}
```

## Practice

Run the example with cargo run -- tea and add a fallback that prints usage when no name is provided.

**Check your work.** With tea, it prints tea. Without an argument, it prints the usage message.

<details>
<summary>Hint</summary>

Match on std::env::args().nth(1).

</details>

[Rust documentation](https://doc.rust-lang.org/std/env/)

[Previous lesson](054-filesystem.md) · [Study guide](../README.md) · [Next lesson](056-time.md)
