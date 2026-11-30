# 2 · Store one neuron

**Goal** Separate the situation supplied by the caller from the parameters kept by a neuron.

- [ ] Read about named fields and methods in [Structs](https://doc.rust-lang.org/book/ch05-01-defining-structs.html) and [Method syntax](https://doc.rust-lang.org/book/ch05-03-method-syntax.html). Find what `self` refers to in a method.
- [ ] On paper label the inputs, weights, bias and result in `100 × 1 + 5 × 2 + 0`. Predict the result when the speed changes to −5. Then restore the speed and change only the bias to 3.
- [ ] Define a `Neuron` struct holding two weights and one bias. A field of type `[f64; 2]` holds exactly two numbers. Add an `impl Neuron` block to define its methods. Make a public constructor called `new` so the example can create a neuron with chosen values.
- [ ] Implement `forward(&self, inputs: [f64; 2]) -> f64`. The receiver `&self` borrows the neuron for reading. Index zero selects the first element. Use your chapter 1 calculation twice and add the bias once. Use the identity activation, which passes the resulting sum through.
- [ ] Create `examples/chapter_02.rs`. Construct one neuron with weights [1, 2] and bias 0. Reuse it for inputs [100, 5] and [100, −5]. Run the example as in chapter 1. Expect 110 and 90. Construct another with bias 3 and verify 113 on the first input.
- [ ] Automate one check. In the example, use `assert_eq!(actual, expected)`. This macro stops the program if the values differ. The small integer-valued results here are exactly representable.
- [ ] Answer: Why do two calls with identical inputs give the same result? Which three numbers would you keep if you wanted to recreate this neuron tomorrow?

**My notes:** Stored values … Values passed on each call … Output …

- [ ] **Ready to continue:** I can trace a forward pass and identify all three parameters.

[Course checklist](../README.md)
