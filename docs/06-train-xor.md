# 6 · Train and evaluate the complete network

**Goal** Learn the XOR function from four labeled examples. A positive class means exactly one input is 1.

| Inputs | Target |
|--------|-------:|
| [0, 0] |      0 |
| [0, 1] |      1 |
| [1, 0] |      1 |
| [1, 1] |      0 |

- [ ] Plot the four points on paper and label them. Try to separate the classes with a single straight line. Explain why a hidden nonlinear layer is useful.
- [ ] Create `examples/xor.rs`. Use chapter 4’s two tanh hidden neurons and one linear output. For a reproducible first run set hidden weights to [0.5, 0.5] and [−0.5, −0.5], hidden biases to −0.25 and 0.75, output weights to [0.4, 0.3] and output bias to 0. Starting the hidden neurons differently lets them learn different responses.
- [ ] Print the four raw predictions before training. Convert a raw score to class 1 when it is at least 0.5 and to class 0 otherwise. Use the raw score when computing the loss.
- [ ] Implement one full-batch training step: clear the nine gradient sums, run forward and backward on each of the four rows, add their gradients, divide each sum by four, then update all parameters once. Use a learning rate of 0.1. One pass over the four rows is an *epoch*.
- [ ] Run 5,000 epochs. Print mean loss every 500 epochs. Recompute all four predictions afterward with the final parameters fixed. Record initial and final loss and the final predicted classes.
- [ ] Check that the classes in table order are 0, 1, 1, 0 and that mean loss is below 0.01. Print raw scores to see how far each is from the decision threshold.
- [ ] If learning stalls, rerun chapter 5’s numerical check, confirm the output stays linear during training, and check that the gradient accumulators reset each epoch. Check the order of the two inputs against the order of the weights.
- [ ] Explain why evaluation must leave parameters unchanged. All four possible binary inputs are present in training, so this checks that the network learned the truth table; it does not measure generalization to new examples.

### Course completion record

| Inputs | Raw score before | Raw score after | Predicted class |
|--------|------------------|-----------------|-----------------|
| [0, 0] |                  |                 |                 |
| [0, 1] |                  |                 |                 |
| [1, 0] |                  |                 |                 |
| [1, 1] |                  |                 |                 |

- [ ] Run the example from the project root with `cargo run --example xor`.
- [ ] Explain one complete update aloud: which value was predicted, how the loss was measured, where a hidden gradient came from, and which line changed the weight.
- [ ] **Finished:** I can run a working MLP, account for its nine learned parameters, and explain how predictions differ from training.

**My notes:** Initial mean loss … Final mean loss … One question for a future experiment …

[Course checklist](../README.md)
