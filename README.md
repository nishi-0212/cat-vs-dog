# 🐱🐶 Cat vs Dog Image Classification

![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-orange?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-grey?logo=googlecolab&logoColor=white)
![Model](https://img.shields.io/badge/Model-CNN-success)

A convolutional neural network (CNN), built from scratch in Keras, that tells cats from dogs.

---

## ✨ Features

- **Data augmentation**: rotation, shifts, shear, zoom and horizontal flips
- **Custom CNN**: four convolution blocks followed by dense layers
- **Early stopping** on validation loss to limit overfitting
- **Training curves** for accuracy and loss

---

## 🧠 How It Works

```
128×128 RGB image
   → [Conv2D + MaxPooling] × 4   (32 → 64 → 128 → 256 filters)
   → Dense 256 → Dense 128
   → Sigmoid (cat or dog)
```

Trained with the Adam optimizer and binary cross-entropy loss.

---

## 📊 Results

About **90% validation accuracy** after 12 epochs, as logged in the notebook.

> The training and validation generators read from the same image folder, so this isn't a true held-out score.

---

## 📈 Dataset

The Kaggle **Cat vs Dog** dataset: 24,959 images (12,490 cats and 12,469 dogs). It isn't included in this repository.

---

## 🚀 Run Locally

1. Open `Cat_vs_Dog.ipynb` in Google Colab
2. Upload the dataset to your Google Drive as `CatvsDog.zip`
3. Run the cells in order (a GPU runtime is recommended)

---

## 🔧 Tech Stack

### 🧩 Languages
![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)

### 🧠 Machine Learning & Deep Learning
![TensorFlow](https://img.shields.io/badge/TensorFlow-orange?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange?logo=scikitlearn&logoColor=white)

### 📊 Data & Storage
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-yellow)

### 🧰 Tools & Deployment
![Pillow](https://img.shields.io/badge/Pillow-lightgrey)
![Google Colab](https://img.shields.io/badge/Google%20Colab-grey?logo=googlecolab&logoColor=white)
