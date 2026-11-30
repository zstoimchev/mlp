# 4 · Connect neurons into a network

**Goal** Build a network with two inputs, two hidden neurons and one output neuron. Trace all three calculations before training.

- [ ] Read [The Rust Book · Vectors](https://doc.rust-lang.org/book/ch08-01-vectors.html). Compare a fixed array with a `Vec<f64>`. A slice `&[f64]` lets a function read a sequence without owning it.
- [ ] Generalize your neuron to a vector of weights and a slice of inputs. Check that lengths match before multiplying corresponding elements. Implement a layer as a collection of neurons. Each receives the same input slice and produces one number.
- [ ] Add a hidden activation called `tanh`, available as a method on `f64`. It smoothly maps a score into the range between −1 and 1. Research its shape; evaluate it at −2, 0 and 2. The final neuron in this project uses identity so its output is a raw score.
- [ ] Connect the layers: inputs → both hidden neurons → their two outputs → the final neuron. Count the weights and biases before looking at the check below.

### A forward pass you can check

Use input [1, 0]. Hidden neuron A has weights [1, 1], bias 0. Hidden neuron B has weights [1, −1], bias 0. The output neuron has weights [2, −1], bias 0.5.

- [ ] Write down both hidden weighted sums before applying tanh. Then write down both hidden activations and the final output.
- [ ] Implement and run `examples/chapter_04.rs`. Expected hidden values are both about 0.761594; final output is about 1.261594. Count check: 6 hidden parameters and 3 output parameters.
- [ ] Repeat with input [0, 1]. Explain why hidden neuron B changes sign. Do both hidden neurons always give identical outputs?
- [ ] Answer: If the hidden activation simply returned its input, why could the two layers be collapsed into a single weighted sum? Try substituting one equation into the next.

**My notes:** Hidden output A … Hidden output B … Which connections use each value? …

- [ ] **Ready to continue:** I can vary the input and reproduce my program’s intermediate numbers on paper.

[Course checklist](../README.md)
