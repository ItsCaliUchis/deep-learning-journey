# Deep Learning Roadmap

A structured learning path covering Deep Learning fundamentals, neural network architectures, training techniques, and advanced audio models.

**Main objective:** Develop the theoretical and practical skills required to build neural networks from scratch, train Deep Learning models, fine-tune pretrained architectures, and apply them to Speech Emotion Recognition (SER).

**Framework:** PyTorch

---

# Phase 1 — Neural Network Fundamentals

- [ ] Artificial neurons
- [ ] Weights and biases
- [ ] Activation functions
  - [ ] Sigmoid
  - [ ] Tanh
  - [ ] ReLU
  - [ ] Softmax
- [ ] Forward propagation
- [ ] Loss functions
- [ ] Backpropagation
- [ ] Gradient descent
- [ ] Computational graphs

**Practical projects:**
- [ ] Implement a single neuron from scratch.
- [ ] Build a small neural network using NumPy.
- [ ] Implement backpropagation.
- [ ] Train a network on a simple classification problem.

# Phase 2 — PyTorch Fundamentals

- [ ] Tensors and tensor operations
- [ ] Automatic differentiation (Autograd)
- [ ] Computational graphs
- [ ] torch.nn and nn.Module
- [ ] Loss functions
- [ ] Optimizers
- [ ] Dataset and DataLoader
- [ ] Training loops
- [ ] Validation and testing
- [ ] Saving and loading models

**Practical projects:**
- [ ] Reimplement a neural network using PyTorch.
- [ ] Train a model on FashionMNIST.
- [ ] Compare different optimizers.

# Phase 3 — Multilayer Perceptrons (MLP)

- [ ] Fully connected layers
- [ ] Network architecture design
- [ ] Weight initialization
- [ ] Batch training
- [ ] Multiclass classification
- [ ] Model evaluation

**Practical projects:**
- [ ] Build an MLP for MNIST.
- [ ] Experiment with different architectures.
- [ ] Analyze overfitting and underfitting.

# Phase 4 — Convolutional Neural Networks (CNN)

- [ ] Convolution operations
- [ ] Kernels and filters
- [ ] Stride and padding
- [ ] Feature maps
- [ ] Pooling
- [ ] Flattening
- [ ] CNN architectures
- [ ] Batch normalization
- [ ] Dropout

**Practical projects:**
- [ ] Implement a CNN from scratch using PyTorch.
- [ ] Train a CNN on MNIST.
- [ ] Train a CNN on CIFAR-10.
- [ ] Compare MLP and CNN performance.

# Phase 5 — Sequence Models

- [ ] Sequential data
- [ ] Recurrent Neural Networks (RNN)
- [ ] Vanishing and exploding gradients
- [ ] Long Short-Term Memory (LSTM)
- [ ] Gated Recurrent Units (GRU)
- [ ] Bidirectional networks
- [ ] Sequence classification

**Practical projects:**
- [ ] Build an RNN for sequence classification.
- [ ] Implement an LSTM.
- [ ] Compare RNN, LSTM and GRU.

# Phase 6 — Transformers and Attention

- [ ] Attention mechanism
- [ ] Self-attention
- [ ] Query, Key and Value
- [ ] Scaled dot-product attention
- [ ] Multi-head attention
- [ ] Positional encoding
- [ ] Transformer encoder
- [ ] Transformer decoder
- [ ] BERT architecture
- [ ] Fine-tuning Transformers

**Practical projects:**
- [ ] Implement self-attention.
- [ ] Build a simplified Transformer.
- [ ] Explore BERT for text classification.

# Phase 7 — Training and Optimization Techniques

- [ ] Loss functions
- [ ] Optimizers: SGD, Adam, AdamW
- [ ] Learning rate scheduling
- [ ] Weight initialization
- [ ] Regularization
- [ ] Dropout
- [ ] Batch normalization
- [ ] Early stopping
- [ ] Data augmentation
- [ ] Transfer learning
- [ ] Fine-tuning
- [ ] Hyperparameter optimization
- [ ] Experiment tracking

**Practical projects:**
- [ ] Compare optimizers.
- [ ] Experiment with learning rates.
- [ ] Analyze the effect of regularization.
- [ ] Implement transfer learning.

# Phase 8 — Audio Processing for Deep Learning

- [ ] Digital audio fundamentals
- [ ] Sampling rate
- [ ] Waveforms
- [ ] Amplitude and frequency
- [ ] Short-Time Fourier Transform (STFT)
- [ ] Spectrograms
- [ ] Mel-spectrograms
- [ ] MFCC
- [ ] Audio segmentation
- [ ] Audio normalization
- [ ] Audio augmentation

**Practical projects:**
- [ ] Load and visualize audio signals.
- [ ] Generate spectrograms and Mel-spectrograms.
- [ ] Extract MFCC features.
- [ ] Build an audio classification pipeline.

# Phase 9 — Advanced Pretrained Audio Models

- [ ] Transfer learning for audio
- [ ] Self-supervised learning
- [ ] Feature extraction with pretrained models
- [ ] Frozen feature extractors
- [ ] Fine-tuning pretrained models
- [ ] wav2vec 2.0
- [ ] HuBERT
- [ ] WavLM
- [ ] Model evaluation and comparison

**Practical projects:**
- [ ] Extract embeddings using wav2vec 2.0.
- [ ] Extract embeddings using HuBERT.
- [ ] Train a classifier using pretrained embeddings.
- [ ] Fine-tune HuBERT for a classification task.
- [ ] Compare frozen and fine-tuned models.

# Phase 10 — Speech Emotion Recognition (SER)

- [ ] SER problem formulation
- [ ] Emotion datasets
- [ ] Data preprocessing
- [ ] Speaker-independent evaluation
- [ ] Feature-based SER
- [ ] MLP-based SER
- [ ] CNN-based SER
- [ ] Transformer-based SER
- [ ] Pretrained audio models for SER
- [ ] Class imbalance
- [ ] Model generalization
- [ ] Error analysis

**Final project:**
Build and compare multiple Speech Emotion Recognition models:

1. MLP using acoustic features.
2. CNN using Mel-spectrograms.
3. wav2vec 2.0 embeddings and fine-tuning.
4. HuBERT embeddings and fine-tuning.
5. WavLM-based SER.

Evaluate models using accuracy, macro F1-score, confusion matrices, training time, and speaker-independent testing.

---

# Learning Principles

- Understand the theory before implementing architectures.
- Implement important concepts from scratch before relying on abstractions.
- Document every experiment.
- Compare architectures instead of relying on a single metric.
- Analyze errors and limitations.
- Prioritize reproducibility and clean code.

# Progress Tracking

Each phase should include theoretical notes, practical implementations, experiments, and documented conclusions.

The roadmap is a living document and can be updated as new concepts and projects are completed.