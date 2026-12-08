# Project 3 · Persistent task tracker

Build a command-line task tracker backed by a local UTF-8 file. Practice structs, enums, validation, modules, and integration tests.

## Build it

1. Define a task with an ID, title, and completion flag. Parse commands into an enum with `Add`, `List`, and `Done` variants.
2. Use one tab-separated record per line containing ID, status, and title. Reject blank titles and titles containing tabs or line breaks. Treat a missing data file as an empty list and report malformed records.
3. Keep data in an explicit file supplied as the first argument so tests can use independent storage. Allocate a new ID greater than any stored ID and handle numeric overflow. Update a task by ID or return an error if it is missing.
4. Write changes only after parsing and validating the full input. Use a temporary file in the same directory and replace the store only after the write succeeds. Test with one process at a time.
5. Keep parsing and record formatting in the library crate. Put command execution and output in the binary crate.

## Check your work

Starting with a missing `tasks.txt`:

| Command | Expected result |
| --- | --- |
| `cargo run -- tasks.txt list` | Empty list |
| `cargo run -- tasks.txt add "Read about traits"` | Task 1 is created |
| `cargo run -- tasks.txt add "Practice iterators"` | Task 2 is created |
| `cargo run -- tasks.txt done 1` | Task 1 is completed |
| `cargo run -- tasks.txt list` | Task 1 is complete and task 2 is open |
| `cargo run -- tasks.txt done 99` | Error and existing tasks remain intact |

[Study guide](../README.md) · [Previous project](02-word-frequency.md) · [Next project](04-parallel-file-totals.md)
