# 🖼️ Image Recognition using Deep Learning

A comprehensive Image Recognition project built with **TensorFlow** and **Keras**, covering the complete workflow from image preprocessing to advanced deep learning models using Convolutional Neural Networks (CNNs) and Transfer Learning.

This repository demonstrates how to build, train, evaluate, and deploy image classification models using popular datasets such as **MNIST**, **CIFAR-10**, and **Cats vs Dogs**.

---

## 📌 Project Overview

This project covers the complete learning pipeline of Image Recognition:

- Image preprocessing
- Exploratory Data Analysis (EDA)
- Building CNN models
- Improving performance using Dropout and Batch Normalization
- Data Augmentation
- Model Evaluation
- Transfer Learning with MobileNetV2
- Saving and loading trained models
- Predicting on new images

---

## 🚀 Features

- Image preprocessing and normalization
- CNN model implementation using TensorFlow/Keras
- Training and validation visualization
- Dropout for reducing overfitting
- Batch Normalization
- Data Augmentation
- Confusion Matrix and Classification Report
- ROC Curve and AUC Score
- Transfer Learning using MobileNetV2
- Model Fine-Tuning
- Save and Load trained models
- Predict custom images

---

## 📂 Datasets Used

### 1. MNIST
- Handwritten digit classification
- 10 classes (0–9)

### 2. CIFAR-10
- Object classification
- 10 object categories

### 3. Cats vs Dogs
- Binary Image Classification
- Downloaded using Kaggle

---

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Kaggle API
- Google Colab

---

## 🧠 Deep Learning Concepts Covered

- Image Recognition
- Deep Learning Basics
- Convolutional Neural Networks (CNN)
- Pooling Layers
- Dense Layers
- Activation Functions
- Dropout
- Batch Normalization
- Data Augmentation
- Transfer Learning
- Fine-Tuning
- Model Evaluation

---

## 📁 Project Structure

```
Image_Recognition/
│
├── Image_Recognition.ipynb
├── README.md
└── mobilenet_cats_dogs.h5 (generated after training)
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Image_Recognition.git
```

Move into the project directory:

```bash
cd Image_Recognition
```

Install dependencies:

```bash
pip install tensorflow numpy matplotlib scikit-learn kaggle kagglehub
```

---

## ▶️ Running the Project

Open the notebook using:

- Google Colab
- Jupyter Notebook

Run the cells sequentially.

---

## 📊 Model Evaluation

The notebook evaluates models using:

- Training Accuracy
- Validation Accuracy
- Test Accuracy
- Confusion Matrix
- Classification Report
- ROC Curve
- AUC Score

---

## 💾 Model Saving

The trained MobileNetV2 model is saved as:

```
mobilenet_cats_dogs.h5
```

You can reload it using:

```python
from tensorflow.keras.models import load_model

model = load_model("mobilenet_cats_dogs.h5")
```

---

## 📸 Prediction on Custom Images

Upload a new image and the trained model predicts its class after preprocessing.

---

## 📈 Learning Roadmap

### Day 1
- Image Recognition
- Deep Learning
- Dataset
- Preprocessing
- Exploratory Data Analysis

### Day 2
- CNN
- Model Training
- Dropout
- Model Evaluation

### Day 3
- Deep CNN
- Data Augmentation
- Batch Normalization
- Advanced Evaluation Metrics

### Day 4
- Transfer Learning
- MobileNetV2
- Fine-Tuning
- Model Deployment

### Day 5
- Predict on New Images
- Portfolio Preparation
- Result Presentation

---

## 🎯 Future Improvements

- ResNet50 implementation
- EfficientNet
- Vision Transformers (ViT)
- Flask/FastAPI deployment
- Streamlit web application
- Real-time webcam prediction

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is intended for educational and learning purposes.

---

## 👨‍💻 Author

**Shubham Kamble**

- GitHub: https://github.com/DataDruid-09
- LinkedIn: www.linkedin.com/in/shubham-kamble-506a31264

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub.
