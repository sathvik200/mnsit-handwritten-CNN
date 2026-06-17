# MNIST Handwritten Digit Classification using Convolutional Neural Networks (CNN)

## Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify handwritten digits from the MNIST dataset. The model learns to recognize digits (0–9) from grayscale images and achieves high classification accuracy on unseen test data.

The project demonstrates the complete deep learning workflow, including data preprocessing, model development, training, evaluation, and model optimization.

---

## Problem Statement

Handwritten digit recognition is a fundamental computer vision task with applications in postal code recognition, bank cheque processing, form digitization, and OCR systems.

The objective of this project is to build a deep learning model capable of accurately classifying handwritten digits into one of ten classes (0–9).

---

## Dataset

The project uses the MNIST dataset, a benchmark dataset for image classification.

### Dataset Statistics

* 60,000 Training Images
* 10,000 Testing Images
* Image Size: 28 × 28 pixels
* Grayscale Images
* 10 Classes (Digits 0–9)

Dataset Source:

```python
from tensorflow.keras.datasets import mnist
```

---

## Features

* Data Visualization
* Image Preprocessing
* Pixel Normalization
* One-Hot Encoding
* Convolutional Neural Network (CNN)
* Dropout Regularization
* Early Stopping
* Model Checkpointing
* Performance Evaluation

---

## Technologies Used

### Programming Language

* Python

### Libraries

* TensorFlow
* Keras
* NumPy
* Matplotlib

---

## Model Architecture

```text
Input Layer (28x28x1)
        │
Conv2D (32 Filters, ReLU)
        │
MaxPooling2D
        │
Conv2D (64 Filters, ReLU)
        │
MaxPooling2D
        │
Flatten
        │
Dropout
        │
Dense Layer
        │
Softmax Output Layer (10 Classes)
```

---

## Data Preprocessing

### Image Normalization

Pixel values are scaled from:

```text
0–255 → 0–1
```

This improves model convergence and training stability.

### Reshaping

Images are reshaped to:

```python
(28, 28, 1)
```

to make them compatible with CNN input requirements.

### Label Encoding

Class labels are converted into categorical vectors using one-hot encoding.

```python
keras.utils.to_categorical()
```

---

## Training Configuration

| Parameter        | Value                    |
| ---------------- | ------------------------ |
| Optimizer        | Adam                     |
| Loss Function    | Categorical Crossentropy |
| Metrics          | Accuracy                 |
| Epochs           | 50                       |
| Validation Split | 30%                      |
| Early Stopping   | Enabled                  |
| Model Checkpoint | Enabled                  |

---

## Results

The CNN model achieves excellent performance on the MNIST dataset.

### Evaluation Metrics

* Accuracy
* Validation Accuracy
* Loss
* Validation Loss

### Performance

```text
Test Accuracy: ~99%
```

The model successfully classifies handwritten digits with high precision and minimal overfitting.

---

## Project Structure

```text
MNIST-Handwritten-Digit-Classification/
│
├── MNSIT Image Classification.ipynb
├── best_model.h5
├── README.md
└── requirements.txt
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/mnist-handwritten-digit-classification.git
```

Navigate to the project directory:

```bash
cd mnist-handwritten-digit-classification
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
MNSIT Image Classification.ipynb
```

Run all cells to train and evaluate the model.

---

## Future Improvements

* Hyperparameter Optimization
* Batch Normalization
* Data Augmentation
* CNN Architecture Experiments
* Transfer Learning Approaches
* Streamlit Deployment for Real-Time Predictions
* Handwritten Digit Recognition from Uploaded Images

---

## Learning Outcomes

Through this project, I gained practical experience in:

* Deep Learning Fundamentals
* Convolutional Neural Networks (CNNs)
* Image Preprocessing Techniques
* Model Evaluation and Optimization
* TensorFlow and Keras Frameworks
* Computer Vision Applications
* Overfitting Prevention Techniques

---

## Author

**Sathvik Karanth**

* Machine Learning Enthusiast
* Python Developer
* Test Engineer (Console QA)

GitHub: https://github.com/sathvik200
