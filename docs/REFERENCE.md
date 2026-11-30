# Reference

Use this page when you meet a term in a chapter.

| Term             | Meaning in this course                                                                                                 |
|------------------|------------------------------------------------------------------------------------------------------------------------|
| Input            | A number supplied for one example, such as the astronaut’s speed.                                                      |
| Parameter        | A number stored in the model that training can change. Each connection has a weight; each neuron here has a bias.      |
| Activation       | A function applied to a neuron’s weighted sum plus bias. Identity leaves it alone; tanh bends it into a bounded value. |
| Forward pass     | Computing outputs from inputs using the current parameters.                                                            |
| Target           | The value you want a prediction to approach.                                                                           |
| Loss             | A measure of prediction error. We use half the squared error for one output.                                           |
| Gradient         | The rates at which loss changes when each parameter changes slightly.                                                  |
| Backpropagation  | Applying the chain rule from output toward input to compute gradients.                                                 |
| Learning rate    | The multiplier that sets the size of each gradient-based update.                                                       |
| Gradient descent | Subtracting learning rate × gradient from each parameter.                                                              |
| Epoch            | One pass over the training examples.                                                                                   |
| Evaluation       | Running predictions with fixed parameters and measuring the results.                                                   |

## Rust notes

| Syntax or command                | Meaning                                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| `fn`, `pub`, `impl`              | Declare a function, expose an item publicly, or define methods for a type.                                               |
| `let`, `mut`                     | Bind a name; allow the value to change.                                                                                  |
| `&self`, `&mut self`             | Borrow the current value for reading or for mutation.                                                                    |
| `[f64; 2]`, `Vec<f64>`, `&[f64]` | A fixed-size array, an owned growable sequence, or a borrowed slice.                                                     |
| `#[test]`                        | An attribute attached to a function. The test runner treats that function as a test.                                     |
| `#[cfg(test)]`                   | Compile the item below it when building in test configuration. Rust library templates often use it on a module of tests. |
| `cargo check`                    | Check the library for compilation errors.                                                                                |
| `cargo run --example NAME`       | Build and run `examples/NAME.rs`.                                                                                        |
| `cargo test`                     | Run automated Rust tests.                                                                                                |
| `cargo fmt`                      | Format Rust source.                                                                                                      |

[Course checklist](../README.md)
