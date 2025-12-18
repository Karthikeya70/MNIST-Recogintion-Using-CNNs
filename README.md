# Image Classification using MLP and CNN

This project focuses on image classification using both **Multi-Layer Perceptrons (MLP)** and **Convolutional Neural Networks (CNN)** on the MNIST dataset. The goal is to understand model performance, representation learning, and generalization across datasets.

---

## 3.1 Using MLP

Train a Multi-Layer Perceptron (MLP) on the **MNIST dataset**, which contains:
- 60,000 training images
- 10,000 test images

If computational resources are limited, a **stratified subset** of the training dataset may be used, while keeping the test dataset unchanged.

### Model Architecture
- Input layer: Flattened MNIST image (28 × 28)
- First hidden layer: 30 neurons
- Second hidden layer: 20 neurons
- Output layer: 10 neurons (corresponding to 10 digit classes)

---

### Experiments and Evaluation

- Compare the MLP model against:
  - Random Forest
  - Logistic Regression
- Evaluation metrics:
  - Accuracy
  - F1-score
  - Confusion matrix
- Analyze and discuss:
  - Model performance
  - Common misclassifications
  - Differences between models

---

### Visualization

- Visualize **t-SNE embeddings** of the 20-neuron hidden layer for all 10 digits.
- Compare t-SNE plots for:
  - Trained MLP
  - Untrained MLP
- Analyze how training affects class separability.

---

### Cross-Dataset Evaluation

- Test the trained MLP on the **Fashion-MNIST dataset**.
- Observe and discuss:
  - Performance differences
  - Generalization behavior
- Compare t-SNE plots of the 20-neuron layer for:
  - MNIST
  - Fashion-MNIST

---

## 3.2 Using CNN

Implement and evaluate Convolutional Neural Networks (CNNs) on the MNIST dataset.

### Custom CNN Architecture

- Convolutional layer:
  - 32 filters
  - Filter size: 3 × 3
- Max pooling layer
- Fully connected layer with 128 neurons
- Output layer with 10 neurons
- ReLU activation function

Train this CNN on the MNIST dataset.

---

### Pretrained CNN Models

- Use any **two pretrained CNN models** (for example):
  - AlexNet
  - MobileNet
  - EfficientNet
- Use these models for **inference only**.

---

### Comparison of Models

Compare the following three models:
1. Custom CNN
2. Pretrained CNN model 1
3. Pretrained CNN model 2

Comparison criteria:
- Accuracy
- F1-score
- Confusion matrix
- Model size (number of parameters)
- Inference time on the MNIST test set

---
