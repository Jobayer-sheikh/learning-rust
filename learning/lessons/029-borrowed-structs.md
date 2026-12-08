# Borrowed structs and static lifetimes

A struct with a borrowed field declares a lifetime parameter. A string literal can be borrowed for 'static. A bound T: 'static requires that T contain no references with shorter lifetimes.

## Example

```rust
struct Word<'a> {
    text: &'a str,
}

fn label() -> &'static str {
    "word"
}

fn main() {
    let input = String::from("rust book");
    let word = Word { text: &input[..4] };
    assert_eq!((label(), word.text), ("word", "rust"));
}
```

## Practice

Write a function that wraps the first whitespace-delimited word in a borrowed Word.

**Check your work.** "hello rust" produces "hello" and empty input produces None.

<details>
<summary>Hint</summary>

Map the result of split_whitespace().next().

</details>

[Rust documentation](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)

[Previous lesson](028-lifetime-elision.md) · [Study guide](../README.md) · [Next lesson](030-drop.md)
