# Learn Rust by practicing

Start with the first lesson and work down the list. The lessons use Rust 2024 and cover stable Rust syntax, the type system, ownership, unsafe Rust, and commonly used Cargo and standard library features. Examples were prepared for Rust 1.100.1. Use the official references below for complete language rules, library API listings, and nightly experiments.

## How to use the lessons

1. Create a scratch package in a terminal. If you are already in the project directory, the following commands create it next to this project.

   ```sh
   cd ..
   cargo new rust_practice --edition 2024
   cd rust_practice
   ```

2. Copy one lesson's example into the scratch package's `src/main.rs` and run `cargo run`. Examples with assertions complete silently when those checks pass.
3. Try the exercise before opening the hint. Add assertions that check the stated result, then run the program again. For an exercise asking you to trigger a compiler error, use `cargo check` and restore a working version after reading the diagnostic.
4. Keep an example you want to revisit in `src/bin/topic_name.rs` and run it with `cargo run --bin topic_name`. Some Cargo exercises ask you to edit the scratch manifest or add more files. Use a separate scratch package if you want to keep those changes isolated.

For a first pass, finish **Values and control flow**, **Ownership and borrowing**, and **Data modeling, patterns, and errors**. Try the temperature converter once you reach error handling and return to the word counter after collections. Continue into traits and concurrency as you need them.

## Getting started

Build and run a program, then practice reading compiler diagnostics.

- [Hello, Rust](lessons/001-hello-rust.md)
- [Cargo basics](lessons/002-cargo-basics.md)
- [Compiler diagnostics](lessons/003-diagnostics.md)

## Values and control flow

Learn how Rust represents values and controls which code runs.

- [Bindings, mutability, and shadowing](lessons/004-bindings.md)
- [Constants](lessons/005-constants.md)
- [Static items](lessons/006-static-items.md)
- [Integer types and overflow](lessons/007-integers.md)
- [Floating-point types](lessons/008-floats.md)
- [Booleans](lessons/009-booleans.md)
- [Characters, bytes, and literals](lessons/010-literals.md)
- [Tuples and unit](lessons/011-tuples.md)
- [Arrays](lessons/012-arrays.md)
- [Functions](lessons/013-functions.md)
- [Expressions, statements, and blocks](lessons/014-expressions.md)
- [Operators](lessons/015-operators.md)
- [Ranges](lessons/016-ranges.md)
- [If and else](lessons/017-if-else.md)
- [Loop, break, and labels](lessons/018-loop-break-labels.md)
- [While, for, and continue](lessons/019-while-for.md)
- [Type inference, casts, and coercions](lessons/020-type-inference-and-coercion.md)
- [Formatting](lessons/021-formatting.md)

## Ownership and borrowing

Practice moves, references, and the lifetimes that describe valid borrows.

- [Ownership and moves](lessons/022-ownership.md)
- [Copy and Clone](lessons/023-copy-clone.md)
- [Shared references](lessons/024-shared-references.md)
- [Mutable references and reborrowing](lessons/025-mutable-references.md)
- [Slices](lessons/026-slices.md)
- [Explicit lifetimes](lessons/027-lifetimes.md)
- [Lifetime elision](lessons/028-lifetime-elision.md)
- [Borrowed structs and static lifetimes](lessons/029-borrowed-structs.md)
- [Destructors and drop order](lessons/030-drop.md)

## Data modeling, patterns, and errors

Build domain types and make missing data and failures explicit.

- [Structs](lessons/031-structs.md)
- [Methods and associated functions](lessons/032-methods.md)
- [Enums and discriminants](lessons/033-enums.md)
- [Match and guards](lessons/034-match.md)
- [Destructuring and bindings in patterns](lessons/035-patterns.md)
- [Pattern binding modes](lessons/036-pattern-binding-modes.md)
- [If let and while let](lessons/037-if-let-while-let.md)
- [Let else](lessons/038-let-else.md)
- [Let chains](lessons/039-let-chains.md)
- [Option](lessons/040-option.md)
- [Result](lessons/041-result.md)
- [Error propagation with the question mark operator](lessons/042-question-mark.md)
- [Custom error types](lessons/043-custom-errors.md)
- [Panics and the never type](lessons/044-panics-and-never.md)

## Collections, text, and everyday library APIs

Choose representations for text, lists, lookup tables, and common input and output tasks.

- [Vectors](lessons/045-vectors.md)
- [Strings and UTF-8](lessons/046-strings.md)
- [HashMap and the entry API](lessons/047-hash-map.md)
- [HashSet](lessons/048-hash-set.md)
- [Ordered maps and sets](lessons/049-btree-collections.md)
- [Queues and heaps](lessons/050-queues-and-heaps.md)
- [Sorting and searching slices](lessons/051-sorting-searching.md)
- [File paths](lessons/052-paths.md)
- [Reading and writing data](lessons/053-io.md)
- [Files and filesystem operations](lessons/054-filesystem.md)
- [Arguments and environment](lessons/055-cli-and-env.md)
- [Time and durations](lessons/056-time.md)

## Generics, traits, and functional tools

Write reusable APIs and compose operations on collections.

- [Generic types and functions](lessons/057-generics.md)
- [Traits and default methods](lessons/058-traits.md)
- [Trait bounds and where clauses](lessons/059-trait-bounds.md)
- [Associated types](lessons/060-associated-types.md)
- [Generic associated types](lessons/061-generic-associated-types.md)
- [Const generics](lessons/062-const-generics.md)
- [Impl Trait](lessons/063-impl-trait.md)
- [Trait objects and dynamic dispatch](lessons/064-trait-objects.md)
- [Trait coherence and the newtype pattern](lessons/065-coherence-and-newtypes.md)
- [Type aliases](lessons/066-type-aliases.md)
- [Derive and common value traits](lessons/067-derive.md)
- [Conversions with From and TryFrom](lessons/068-from-try-from.md)
- [Operator overloading](lessons/069-operator-overloading.md)
- [Closures and captures](lessons/070-closures.md)
- [Fn, FnMut, and FnOnce](lessons/071-closure-traits.md)
- [Function pointers](lessons/072-function-pointers.md)
- [Iterator adapters and consumers](lessons/073-iterators.md)
- [Implementing Iterator and IntoIterator](lessons/074-custom-iterators.md)
- [Advanced trait bounds and fully qualified syntax](lessons/075-advanced-trait-bounds.md)
- [Precise capture and opaque return lifetimes](lessons/076-precise-capture.md)

## Packages, modules, macros, and tooling

Organize a project, configure builds, and verify behavior.

- [Packages, crates, and modules](lessons/077-packages-and-modules.md)
- [Visibility and privacy](lessons/078-visibility.md)
- [Paths, use, and re-exports](lessons/079-imports-and-reexports.md)
- [Attributes and lint levels](lessons/080-attributes.md)
- [Conditional compilation](lessons/081-conditional-compilation.md)
- [Declarative macros](lessons/082-declarative-macros.md)
- [Macro hygiene and expansion](lessons/083-macro-hygiene.md)
- [Procedural macros](lessons/084-procedural-macros.md)
- [Cargo dependencies and lockfiles](lessons/085-dependencies.md)
- [Cargo features](lessons/086-cargo-features.md)
- [Cargo workspaces](lessons/087-workspaces.md)
- [Build scripts](lessons/088-build-scripts.md)
- [Unit and integration tests](lessons/089-testing.md)
- [Rustdoc and documentation tests](lessons/090-rustdoc.md)
- [Rustfmt and Clippy](lessons/091-rustfmt-clippy.md)
- [Profiles and debug assertions](lessons/092-profiles.md)
- [Editions and edition migration](lessons/093-editions.md)

## Smart pointers and concurrency

Share ownership and coordinate independent work.

- [Box and recursive data](lessons/094-box.md)
- [Deref and deref coercion](lessons/095-deref.md)
- [Rc and Weak](lessons/096-rc-and-weak.md)
- [Cell and RefCell](lessons/097-interior-mutability.md)
- [Cow and borrowing on demand](lessons/098-cow.md)
- [Threads and scoped threads](lessons/099-threads.md)
- [Send and Sync](lessons/100-send-sync.md)
- [Arc and shared ownership across threads](lessons/101-arc.md)
- [Mutex and RwLock](lessons/102-locks.md)
- [Channels and message passing](lessons/103-channels.md)
- [Atomics and memory ordering](lessons/104-atomics.md)
- [OnceLock and LazyLock](lessons/105-one-time-initialization.md)
- [Blocking coordination with barriers and condition variables](lessons/106-coordination.md)

## Async Rust

Learn how futures run, pause, and wake up.

- [Async functions and await](lessons/107-async-await.md)
- [Futures, Poll, and wakers](lessons/108-futures-and-wakers.md)
- [Pin and Unpin](lessons/109-pin.md)
- [Async closures](lessons/110-async-closures.md)
- [Async trait methods](lessons/111-async-traits.md)
- [Async tasks, cancellation, and runtimes](lessons/112-async-tasks.md)

## Low-level Rust

Study these after borrowing and traits. Practice with small programs and explicit safety invariants.

- [Unsafe blocks and contracts](lessons/113-unsafe-rust.md)
- [Raw pointers and provenance](lessons/114-raw-pointers.md)
- [Unsafe traits and implementations](lessons/115-unsafe-traits.md)
- [Unions](lessons/116-unions.md)
- [Type layout and repr](lessons/117-layout.md)
- [C ABI and foreign function interfaces](lessons/118-ffi.md)
- [MaybeUninit and initialization](lessons/119-maybe-uninit.md)
- [PhantomData, variance, and drop checking](lessons/120-phantom-data.md)
- [Dynamically sized types](lessons/121-dynamically-sized-types.md)
- [Inline assembly](lessons/122-inline-assembly.md)
- [Core, alloc, and no_std](lessons/123-no-std.md)
- [Type subtyping and variance](lessons/124-variance.md)

## Additional language and library topics

Fill in specialized syntax and practice less common APIs.

- [Block labels](lessons/125-block-labels.md)
- [Constant evaluation and const functions](lessons/126-const-functions.md)
- [Thread-local storage](lessons/127-thread-local.md)
- [Non-exhaustive types](lessons/128-non-exhaustive.md)
- [Blanket implementations and reusable bounds](lessons/129-blanket-implementations.md)
- [Trait object upcasting](lessons/130-trait-upcasting.md)
- [Sized types and recursive layout](lessons/131-sized-types.md)
- [Cross-compilation and Cargo targets](lessons/132-targets.md)
- [Networking with TCP](lessons/133-tcp.md)
- [Never type in generic APIs](lessons/134-never-type.md)
- [Allocator-aware collections](lessons/135-allocators.md)
- [Conditional selection with cfg_select](lessons/136-cfg-select.md)
- [C-variadic functions](lessons/137-c-variadic-functions.md)
- [Turbofish and explicit generic arguments](lessons/138-turbofish.md)
- [Generic defaults and default trait parameters](lessons/139-generic-defaults.md)
- [Borrow, AsRef, and AsMut](lessons/140-borrow-asref.md)
- [Memory replacement and partial moves](lessons/141-mem-replacement.md)
- [Zero-sized and marker types](lessons/142-zero-sized-types.md)
- [Unsafe attributes and external symbols](lessons/143-unsafe-attributes.md)
- [Packed layouts and unaligned reads](lessons/144-packed-layout.md)
- [Async blocks and async move](lessons/145-async-blocks.md)
- [Running child processes](lessons/146-processes.md)
- [UnsafeCell and aliasing](lessons/147-unsafe-cell.md)
- [Exit codes and Termination](lessons/148-termination.md)
- [Structured cleanup with DropGuard](lessons/149-drop-guard.md)
- [Nightly and feature gates](lessons/150-nightly-feature-gates.md)

## Practice projects

- [Temperature converter](projects/01-temperature-converter.md)
- [Word frequency counter](projects/02-word-frequency.md)
- [Persistent task tracker](projects/03-task-tracker.md)
- [Parallel file totals](projects/04-parallel-file-totals.md)

## Official references

- Read a beginner-friendly explanation or compare approaches. [The Rust Programming Language](https://doc.rust-lang.org/book/)
- Look up language grammar, semantics, attributes, linkage, or target-specific rules. [The Rust Reference](https://doc.rust-lang.org/reference/)
- Explore standard library modules, types, methods, and examples. [Standard library](https://doc.rust-lang.org/std/)
- Look up manifests, dependencies, workspaces, profiles, and commands. [The Cargo Book](https://doc.rust-lang.org/cargo/)
- Track edition-specific migrations and language changes. [Edition Guide](https://doc.rust-lang.org/edition-guide/) · [Release notes](https://doc.rust-lang.org/releases.html)
- Study unsafe invariants and FFI in more depth. [The Rustonomicon](https://doc.rust-lang.org/nomicon/)
- Look up experimental compiler flags and library APIs for a specific nightly. [The Unstable Book](https://doc.rust-lang.org/nightly/unstable-book/) · [Nightly standard library](https://doc.rust-lang.org/nightly/std/)
