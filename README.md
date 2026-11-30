# Build a neural network in Rust

A self-paced workbook for your existing Cargo library, `mlp`. By the end you will be able to trace one prediction, explain each parameter update, and train a two-layer network from examples. The course assumes familiarity with basic programming and starts Rust from the first function.

## Start here

- [ ] Put this folder at `mlp/docs/` beside `Cargo.toml`. Open the project root in RustRover.
- [ ] In the project terminal run `cargo check`. Cargo is Rust’s build tool. A successful check means the crate type-checks.
- [ ] Open chapter 1. Stop at its first exercise if that is enough for today.

## Course checklist

- [ ] [1 · One weighted input](docs/01-weighted-input.md) — write and call a Rust function.
- [ ] [2 · A neuron](docs/02-single-neuron.md) — store weights and a bias, then verify a prediction.
- [ ] [3 · One learning step](docs/03-weight-learning.md) — derive an update and watch the error shrink.
- [ ] [4 · A network](docs/04-neuron-network.md) — connect neurons and trace a nonlinear forward pass.
- [ ] [5 · Backpropagation](docs/05-backpropagation.md) — calculate gradients and check one independently.
- [ ] [6 · Train XOR](docs/06-train-xor.md) — train, freeze the weights, and inspect all four predictions.

## How to use the workbook

Predict on paper, implement in your own words, run the check, then explain any surprise. Mark a box by changing `[ ]` to `[x]`. Each chapter has room for notes and a checkpoint. Its “ready to continue” box is the stopping point. For a review, share the function you wrote, the output you expected, and what actually happened.

Keep reusable calculations in `src/lib.rs` and small runnable programs in `examples/`. Run commands from the directory containing `Cargo.toml`. The stock library template may contain an example function and tests. You can replace that starter content after inspecting it. Your astronaut game is a separate project; here its coordinates are just practice data.

[Glossary and command reference](docs/REFERENCE.md)
