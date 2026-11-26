# Neural Networks

This repository documents my journey of learning neural networks, starting with the basic Perceptron and progressing towards deeper neural network architectures.

The implementations are built using **Python and NumPy**, with a focus on understanding the mathematical concepts and internal working of neural networks before moving towards deep learning frameworks such as PyTorch.

## Repository Contents

### 1. Perceptron and Multi-Layer Perceptron

**Notebook:** `Perceptron_and_MLP.ipynb`

This notebook covers the implementation of two fundamental neural network architectures from scratch.

**Simple Perceptron**
- Trained on the Iris dataset.
- Uses two input features.
- Implements the Step activation function.
- Includes weight updates using the Perceptron learning rule.
- Evaluates the model using test accuracy.

**Multi-Layer Perceptron**
- Trained on the XOR dataset.
- Architecture: 2 input neurons, 2 hidden neurons and 1 output neuron.
- Uses Sigmoid activation.
- Implements forward propagation and backpropagation manually.
- Updates weights and biases using gradient descent.

### 2. Neural Network Fundamentals

**Notebook:** `01_Fundamentals_of_Neural_Netwotks.ipynb`

This notebook focuses on understanding how neural networks learn and how different training techniques affect their performance.

**Model Architecture**
- Input Layer: 4 neurons
- Hidden Layer: 4 neurons with Sigmoid activation
- Output Layer: 3 neurons with Softmax activation

**Concepts Implemented**
- Forward Propagation
- Activation Functions: Sigmoid and Softmax
- Cross-Entropy Loss
- Backpropagation
- Gradient Calculation
- Weight and Bias Updates
- Gradient Descent

**Training Experiments**
- Training Loss and Convergence
- Feature Standardization
- Learning Rate Experiments
- Training and Validation Loss
- Overfitting and Generalization
- Early Stopping
- Stochastic Gradient Descent (SGD)
- Mini-Batch Gradient Descent

## Technologies Used

- Python
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
Neural-Networks/
│
├── Perceptron_and_MLP.ipynb
│
├── 01_Fundamentals_of_Neural_Netwotks.ipynb
│
└── README.md
```

## Learning Roadmap

The repository will continue to expand as I explore more advanced neural network concepts.

- [x] Perceptron from scratch
- [x] Multi-Layer Perceptron from scratch
- [x] Neural Network Fundamentals
- [ ] PyTorch Fundamentals
- [ ] Deep Neural Networks
- [ ] Convolutional Neural Networks (CNNs)
- [ ] Recurrent Neural Networks (RNNs), LSTMs and GRUs
- [ ] Attention Mechanism
- [ ] Transformers
- [ ] Large Language Models (LLMs)

## Objective

The primary objective of this repository is to build a strong understanding of neural networks by implementing their core components from scratch, experimenting with different training techniques, and gradually progressing towards modern deep learning architectures.

