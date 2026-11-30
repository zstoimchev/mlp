# 5 · Follow the error backward

**Goal** Compute all nine gradients for the network from chapter 4 and check that their signs and sizes make sense.

### Forward values to remember

For a single example, call the inputs x, the two hidden tanh outputs h, the output weights v, and the prediction p. The target is t. The loss is 0.5 × (p − t)².

- [ ] Read about the chain rule for a composition of two functions. Draw the path from one hidden weight to the prediction, then to the loss. Write down the intermediate values needed for that path.
- [ ] Return or store the input, hidden activations and prediction from one forward pass. Treat these as temporary data for that example.
- [ ] Start with a target of 1 for chapter 4’s [1, 0] example. Compute the output error e = p − t. The output has identity activation, so each output-weight gradient is e × its hidden input. The output-bias gradient is e.
- [ ] For hidden neuron j compute its error signal d[j] = e × v[j] × (1 − h[j]²). The middle term measures how much the final neuron uses this hidden neuron. The last term is the slope of tanh at its original score.
- [ ] For each incoming hidden weight from input i, compute d[j] × x[i]. The corresponding bias gradient is d[j]. Store gradients in the same order as their parameters. Keep parameter updates in a separate step so the backward calculation uses the original output weights.
- [ ] Check one prediction about the result: since the second input is zero, both hidden weights connected to that input have zero gradient for this example.

### An independent check

- [ ] Pick hidden neuron A’s first weight. Save its original value w. Compute the loss at w + 0.00001 and w − 0.00001 with every other parameter fixed. Restore w afterward.
- [ ] Divide the difference between those losses by 0.00002. This estimates the gradient using only forward passes. Compare it with your backward result. For this example both should be about 0.220 (absolute difference between the two methods below 0.000001).
- [ ] Repeat for an output weight and a bias. If they disagree, first check the error sign, the activation derivative, and whether any parameter changed early.
- [ ] Apply a small update using all nine gradients and confirm that loss on this example falls. Explain why the numerical check used two forward passes per parameter.

**My notes:** Parameter … backward result … numerical estimate … discrepancy …

- [ ] **Ready to continue:** I can independently check a hidden weight gradient before trusting a training loop.

[Course checklist](../README.md)
