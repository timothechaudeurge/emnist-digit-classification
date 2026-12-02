# 🔢 EMNIST Digit Classification with PyTorch

Deep learning project for handwritten digit classification using the **EMNIST Digits** dataset and **PyTorch**.

The project implements and evaluates neural network architectures for recognizing handwritten digits from grayscale images.

---

## 📌 Overview

The objective of this project is to build an end-to-end image classification pipeline capable of recognizing handwritten digits from **0 to 9**.

The project covers:

- 📚 Dataset loading and preprocessing
- 🧠 Neural network implementation with PyTorch
- 🔥 Convolutional Neural Network (CNN)
- 🧪 Model training and evaluation
- 📉 Training and validation loss analysis
- 🔍 Confusion matrix analysis
- ✍️ Prediction on custom handwritten images
- 💾 Model saving

---

## 📊 Dataset

This project uses the **EMNIST Digits** dataset through `torchvision.datasets.EMNIST`.

Each sample is a grayscale image representing one of the ten digit classes:

**0 → 9**

The images are processed to match the input format expected by the neural network.

### Preprocessing

The preprocessing pipeline includes:

- Conversion to grayscale
- Conversion to PyTorch tensors
- Rotation correction
- Horizontal flipping
- Normalization

---

## 🧠 Model Architecture

The main model used in the project is a **Convolutional Neural Network (CNN)** implemented with PyTorch.

### CNN architecture

```text
Input: 1 × 28 × 28
        │
        ▼
Conv2D (1 → 8, 3×3)
        │
       ReLU
        │
   Max Pooling
        │
        ▼
Conv2D (8 → 16, 3×3)
        │
       ReLU
        │
   Max Pooling
        │
        ▼
      Flatten
        │
        ▼
Linear (400 → 100)
        │
       ReLU
        │
     Dropout
        │
        ▼
Linear (100 → 10)
        │
        ▼
   Digit prediction
```

The project also contains an **MLP architecture** implemented as a comparison model.

---

## ⚙️ Training

The CNN is trained using supervised learning.

### Training configuration

| Parameter | Value |
|---|---:|
| Epochs | 3 |
| Batch size | 256 |
| Learning rate | 0.001 |
| Optimizer | AdamW |
| Loss function | Cross-Entropy Loss |

Training is performed on **CUDA when available**, otherwise on CPU.

---

## 📈 Training Results

The training and validation losses are tracked throughout the training process.

### Loss evolution by epoch

![Training and validation loss](screenshots/loss_by_epoch.png)

### Loss evolution by batch

![Training and validation loss by batch](screenshots/loss_by_batch.png)

These visualizations make it possible to monitor the learning process and identify potential convergence or overfitting behaviour.

---

## 🔍 Evaluation

The model is evaluated on the EMNIST test dataset.

The project calculates the classification accuracy and generates a normalized confusion matrix to analyze the predictions for each digit class.

### Confusion Matrix

![Confusion matrix](screenshots/confusion_matrix.png)

The confusion matrix provides a more detailed view of the model's classification behaviour and highlights potential confusion between visually similar digits.

---

## ✍️ Custom Handwritten Digit Prediction

In addition to evaluating the model on the EMNIST test dataset, the project tests the trained model on a custom handwritten digit image.

The image is resized and normalized using a preprocessing pipeline before being passed to the trained model.

The model outputs:

- The predicted digit
- The probability distribution across the ten classes

### Example prediction

![Custom digit prediction](screenshots/custom_digit_prediction.png)

### Prediction probabilities

![Prediction probabilities](screenshots/prediction_probabilities.png)

This experiment provides a simple demonstration of how the trained model can be applied to previously unseen handwritten images.

---

## 🛠️ Technologies

- **Python**
- **PyTorch**
- **Torchvision**
- **NumPy**
- **Matplotlib**
- **Scikit-learn**
- **PIL**
- **timm**

---

## 📁 Repository Structure

```text
emnist-digit-classification/
│
├── Projet EMNIST Digits.ipynb
├── model_digits.pth
├── screenshots/
│   ├── loss_by_epoch.png
│   ├── loss_by_batch.png
│   ├── confusion_matrix.png
│   ├── custom_digit_prediction.png
│   └── prediction_probabilities.png
│
└── README.md
```

---

## 🚀 Possible Improvements

Several improvements are planned for future versions of the project:

- Increase the number of training epochs
- Optimize the CNN architecture
- Add data augmentation
- Add more variations of handwritten digits to the custom dataset
- Add smaller handwritten digit examples
- Investigate the confusion between digits such as **4 and 6**
- Perform more extensive hyperparameter tuning

---

## 💡 Key Takeaways

This project helped strengthen my understanding of:

- Convolutional Neural Networks
- Image preprocessing
- PyTorch model implementation
- Supervised learning
- Model optimization
- Classification evaluation
- Confusion matrix analysis
- Applying a trained model to custom data

---

## 📚 Dataset

**EMNIST — Extended MNIST**

The dataset is accessed through `torchvision.datasets.EMNIST`.

Please refer to the original dataset and its terms for information regarding dataset usage and licensing.
