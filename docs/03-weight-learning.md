# 3 · Change one weight deliberately

**Goal** Follow a prediction, error, gradient and update before writing a loop.

### First update

Keep the position weight fixed at 1, the bias at 0 and the velocity at 5. Let the velocity weight start at 1. The target is the observed position 110. Use learning rate 0.01.

- [ ] Calculate the prediction `100 + 5 × w`, the signed error `prediction − target`, and the loss `0.5 × error²`.
- [ ] Research the derivative of a square and the chain rule. Increasing the prediction by a tiny amount changes the loss at a rate equal to the error. Increasing the weight changes the prediction at a rate equal to the input connected to it. Multiply these rates: `gradient = error × input`.
- [ ] Predict whether the weight should rise or fall. Calculate `new_weight = old_weight − learning_rate × gradient`.
- [ ] Implement one update in `examples/chapter_03.rs` and run it. Rust uses `let mut` to introduce a mutable binding. A method with `&mut self` may modify the borrowed neuron. Print before and after.

| Check                    |   Expected |
|--------------------------|-----------:|
| First prediction / loss  | 105 / 12.5 |
| Velocity-weight gradient |        −25 |
| Updated velocity weight  |       1.25 |
| Next prediction          |     106.25 |

### Generalize the calculation

- [ ] Repeat the single-weight step ten times. Does the loss shrink? Why does the update become smaller as the prediction improves?
- [ ] In a **separate** practice run, train the two weights and bias together. Use small inputs [1, 2], target 3, all parameters initially zero, and learning rate 0.1. Each weight gradient is the original error times its input. The bias gradient is the original error times 1. Compute all gradients from the same forward pass before applying any update.
- [ ] Verify first-step weights [0.3, 0.6], bias 0.3 and next prediction approximately 1.8. Use a tolerance, for example `(actual - expected).abs() < 1e-9`, when checking decimals.
- [ ] Answer: Could several sets of parameters fit this one example? Why would varying the training examples matter?

**My notes:** The sign of my first gradient meant … A parameter actually changed on the line …

- [ ] **Ready to continue:** I can explain the difference between computing a gradient and applying it.

[Course checklist](../README.md)
