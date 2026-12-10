# From Matrices to Models: Algorithmic Foundations of Neural Networks and Optimization

**Short-Term Training Programme (STTP)**
Department of Mathematics, Cochin University of Science and Technology (CUSAT)

Coordinator: **Dr Linu Pinto**, Assistant Professor, Department of Mathematics, CUSAT.
Full notes for all sessions: [github.com/linupinto/STTP-MTM-Dec2026](https://github.com/linupinto/STTP-MTM-Dec2026)

Lecture slides for Days 2 and 4 by **Dr. Savitha K N**, Assistant Professor, Mahatma Gandhi Govt. Arts College, Mahe.

## Lectures

| Day | Date | Topic | Lecturer | Slides |
|---|---|---|---|---|
| Day 1 | 7 December 2026| | Dr Linu Pinto | — |
| Day 2 | 8 December 2026 | Neural Network Architecture (Sessions 1 and 2) | Dr Savitha K N | [Day 2 folder](Day%202/) |
| Day 3 | 9 December 2026|  | Dr Linu Pinto | — |
| Day 4 | 10 December 2026 | Recurrent Neural Networks (Sessions 1 and 2) | Dr Savitha K N | [Day 4 folder](Day%204/) |
| Day 5 | 11 December 2026 |  | Dr Linu Pinto | — |

## Day 2: Neural Network Architecture (4 hrs)

- What a neural network and a multilayer perceptron (MLP) are
- A worked example: a small network on real-world style data
- The input layer and why inputs are scaled
- Weights and bias, with the notation $w_{jk}^{(\ell)}$ and the weight matrices
- The hidden layer, in neuron-by-neuron and matrix form
- Activation functions: why they are needed, sigmoid, tanh and ReLU
- The output layer and how to read its result
- The full forward pass and the number of parameters
- How a network learns: the loss and gradient descent
- A live demo with [TensorFlow Playground](https://playground.tensorflow.org)

## Day 4: Recurrent Neural Networks (4 hrs)

One running example throughout: predicting tomorrow's temperature from the last three days of weather.

**Session 1: Memory and the forward pass**
- Why sequences need a model with memory: order matters
- From the MLP to the RNN: the recurrent idea and the hidden state
- The RNN unrolled over time, with neurons, weights and biases
- One time step: the equations, in matrix form, beside the MLP
- Why tanh is used for the memory
- Parameter sharing: the same weights every day
- A worked example over three days, and the loss

**Session 2: Backpropagation through time (BPTT)**
- The idea of BPTT: backpropagation on the unrolled network
- The same three rules as the MLP, along the chain
- Every gradient step by step, with the chain rule and dimension checks
- Why the gradients of shared weights add over the days
- All formulas at once, and a batch of m sequences
- Batch examples: several weather stations, and sliding windows on one long record
- Vanishing and exploding gradients, and the remedies (gradient clipping, LSTM and GRU)
