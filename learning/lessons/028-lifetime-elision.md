# Lifetime elision

With one input lifetime, the compiler uses it for elided borrowed outputs. In a method with &self or &mut self, the receiver lifetime takes precedence for elided outputs.

## Example

```rust
struct Message(String);

impl Message {
    fn text(&self) -> &str {
        &self.0
    }
}

fn trim(text: &str) -> &str {
    text.trim()
}

fn main() {
    let message = Message(String::from("  hi  "));
    assert_eq!(trim(message.text()), "hi");
}
```

## Practice

Rewrite both signatures with explicit lifetime parameters.

**Check your work.** The assertions still pass.

<details>
<summary>Hint</summary>

Use fn text<'a>(&'a self) -> &'a str and apply the same relationship to trim.

</details>

[Rust documentation](https://doc.rust-lang.org/reference/lifetime-elision.html)

[Previous lesson](027-lifetimes.md) · [Study guide](../README.md) · [Next lesson](029-borrowed-structs.md)
