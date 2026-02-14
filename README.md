# Experimental-Analysis-of-MLP-Models-on-the-MNIST-Dataset
Comparative Study of Network Depth, Activation Functions, and Learning Rates on MLP Performance

## 🎯 **Objective**

To empirically analyze how different **initializers, activation functions, dropout rates, network depth, and learning rates** affect MLP performance on a **multi-class classification task** using the MNIST dataset.

---

## 🗂 **Dataset**

* **MNIST handwritten digits**
* 60,000 training samples
* 10,000 test samples
* 5,000 samples used as validation set
* Input size: 28 × 28 grayscale images
* Number of classes: 10

---

## ⚙️ **Experiments Conducted**

* **Experiments 1–7:**

  * 2 hidden layers (300, 100 neurons)
  * Learning rate = 0.1
  * Comparison of different initializers, activations, and dropout
* **Experiment 8:**

  * Same architecture with **learning rate = 0.5**
* **Experiment 9:**

  * 10 hidden layers (100 neurons each)
* **Experiment 10:**

  * 20 hidden layers (100 neurons each)
* **Experiment 11 (Graduate level):**

  * 4 hidden layers (100–300–300–100)
  * Optimal hyperparameter selection based on prior experiments

---

## 📈 **Key Components**

* Mini-batch SGD (batch size = 64)
* Early stopping enabled
* Accuracy and loss learning curves for **all experiments**
* Training accuracy, test accuracy, and stopping epochs reported

---

## 🔍 **Key Findings**

* ReLU + He initialization consistently outperformed sigmoid-based models
* High dropout reduced overfitting in deeper networks
* Excessive depth without regularization led to optimization failure
* Learning rate played a critical role in training stability

---


