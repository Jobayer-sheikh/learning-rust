# Project 2 · Word frequency counter

Read a UTF-8 file and report word counts. Practice strings, maps, iterators, and filesystem errors. [Strings](../lessons/046-strings.md) · [HashMap](../lessons/047-hash-map.md) · [Files](../lessons/054-filesystem.md)

## Build it

1. Accept one filename and read it into a `String`. Propagate missing-file and decoding errors.
2. Split at whitespace. For this exercise, trim ASCII punctuation from both ends of each token, skip empty tokens, and use lowercase words as keys.
3. Count tokens using a hash map. Collect the resulting pairs and sort by decreasing count, then alphabetically for ties.
4. Print each result as `word count` on its own line. Add tests for an empty file, a punctuation-only token, mixed case, and equal counts.

Create `sample.txt` with these two lines.

```text
Tea, rice and tea.
Rice! Milk and tea.
```

## Check your work

Run `cargo run -- sample.txt` and compare its output.

```text
tea 3
and 2
rice 2
milk 1
```

An empty file prints zero lines. A missing file produces an error and a nonzero exit status.

[Study guide](../README.md) · [Previous project](01-temperature-converter.md) · [Next project](03-task-tracker.md)
