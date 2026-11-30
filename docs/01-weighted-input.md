# 1 · One weighted input

**Goal** Write a function that multiplies two numbers. Call it from another file and explain every symbol you typed.

### First sitting · Work on paper

Imagine the astronaut falls five pixels per frame. One input is its speed, and a weight of two counts two frames of movement. The product is displacement. You would need the starting position to obtain a final position.

- [x] Predict all four products before opening the editor.

| Input | Weight | My prediction | Program result |
|------:|-------:|---------------|----------------|
|     5 |      2 | 10            | 10             |
|    −5 |      2 | -10           | -10            |
|     5 |      0 | 0             | 0              |
|     5 |    0.5 | 2.5           | 2.5            |

### Learn just enough Rust

- [x] Read “Parameters” and “Functions with Return Values” in [The Rust Book · Functions](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html).
- [x] Sketch this function’s signature. Use `pub` for public visibility, `fn` to declare a function, and `weighted_input` for its name. Inside parentheses, give each argument a name followed by a colon and its type. Use `f64`, a 64-bit floating-point number like C’s `double`. We use it throughout to make later numerical checks easier.
- [x] Put `-> f64` after the arguments to declare the return type. Inside braces, write the product as the final expression. Leave that expression without a trailing semicolon.
- [x] Write this in `src/lib.rs`. Run `cargo check`. If it reports an error, read the first message and the line it points to.

### Call your function

- [x] Create `examples/chapter_01.rs`. The following is a caller you can use with your own function.

```rust
fn main() {
    let result = mlp::weighted_input(5.0, 2.0);
    println!("{result}");
}
```

`main` is the entry point of the example. `let` introduces a local binding. `::` selects a name inside the crate. `println!` is a macro that prints a line; the braces inside the string insert the value of the binding. The semicolons finish those statements.

- [x] Run `cargo run --example chapter_01`. Try each input pair and finish the table.
- [x] Add a semicolon to the final multiplication in your library function. Read the compiler message. Rust now treats the multiplication as a statement and the body yields `()`, called *unit*. Restore the working version.
- [x] Explain why replacing multiplication with addition can still pass `cargo check`. Which row of your table would expose the mistake?

**My notes:** The inputs describe … The weight controls … The semicolon …

- [x] **Ready to continue:** I can write the function again from its description and explain why changing the sign of the input changes the result.

[Course checklist](../README.md)
