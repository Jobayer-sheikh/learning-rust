# Project 4 · Parallel file totals

Build a command-line tool that reads several UTF-8 files and reports the number of lines in each. Practice paths, I/O errors, scoped threads, and deterministic output.

## Build it

1. Read filenames from the command line. Collect owned paths so workers can borrow them safely from a thread scope.
2. First, implement sequential file processing and test empty, one-line, and missing files. Use the count from `str::lines()` as your definition of a line.
3. Use scoped threads to process inputs in parallel. Have each worker return its file index and an `io::Result<usize>`. For the initial version, use at most four workers by distributing paths in chunks.
4. Print in the order paths were given. Include a total for successful inputs and an error for each failed file. Return a nonzero exit status if any file failed.
5. Compare output to the sequential version for both successful and mixed-result cases.

## Check your work

Create `first.txt` with two lines, `second.txt` with one line, and leave `missing.txt` absent.

| Command | Expected result |
| --- | --- |
| `cargo run -- first.txt second.txt` | First file 2, second file 1, total 3 |
| `cargo run -- second.txt first.txt` | Second file appears before first file, total 3 |
| `cargo run -- first.txt missing.txt` | First file 2, an error for missing file, total 2, nonzero exit |

[Study guide](../README.md) · [Previous project](03-task-tracker.md)
