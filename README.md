# 😷 Face Mask Detection Using Deep Learning

## 📌 Project Overview

Face Mask Detection is a Deep Learning project that uses a Convolutional Neural Network (CNN) to identify whether a person is wearing a face mask or not.

The model analyzes an uploaded image and predicts one of two categories:

- With Mask
- Without Mask

The project uses Python, TensorFlow, Keras, and OpenCV for image processing and model development.

## 🎯 Objectives

- Detect whether a person is wearing a face mask.
- Classify images into two categories.
- Apply image preprocessing techniques.
- Train a CNN-based deep learning model.
- Reduce overfitting using L2 Regularization and Dropout.

## 🚀 Features

- Image dataset loading from Kaggle.
- Image preprocessing and resizing.
- Image normalization.
- CNN-based image classification.
- L2 Regularization.
- Dropout to reduce overfitting.
- Model training and validation.
- Classification report.
- Image upload for prediction.
- Prediction confidence percentage.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| TensorFlow | Deep Learning |
| Keras | CNN Model Development |
| OpenCV | Image Processing |
| NumPy | Numerical Operations |
| Pandas | Data Handling |
| Matplotlib | Image Visualization |
| Scikit-learn | Dataset Splitting and Evaluation |
| Google Colab | Development Environment |

## 🧠 Deep Learning Model

The project uses a Convolutional Neural Network (CNN).

Model architecture includes:

- Input Layer
- Convolutional Layers
- Max Pooling Layers
- Flatten Layer
- Dense Layers
- L2 Regularization
- Dropout Layers
- Output Layer

**Training Configuration:**
- Image Size: 48 × 48
- Optimizer: Adam
- Epochs: 20
- Loss Function: Sparse Categorical Crossentropy
- Test Size: 20%

## 📂 Dataset

The project uses the Face Mask Detection dataset from Kaggle.

Dataset Link:

https://www.kaggle.com/datasets/debarghamitraroy/face-mask-detection

The dataset contains two image categories:

1. With Mask
2. Without Mask

## ⚙️ Project Workflow

1. Download the dataset.
2. Load images from the dataset folders.
3. Resize images to 48 × 48.
4. Normalize image data.
5. Split the dataset into training and testing sets.
6. Build the CNN model.
7. Train the model.
8. Evaluate the model using a classification report.
9. Upload a new image.
10. Predict whether the person is wearing a mask.

## 📊 Prediction Output

The model predicts one of the following:

- With Mask
- Without Mask

It also displays the prediction confidence percentage.

## ▶️ How to Run

This project was developed using Google Colab.

1. Open Google Colab: https://colab.research.google.com/
2. Upload the project notebook.
3. Run the installation and import cells.
4. Download the dataset when prompted.
5. Execute the preprocessing and model training cells.
6. Upload an image for mask detection.
7. View the prediction result.

## 📚 Libraries Required

- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenDatasets

## 🔮 Future Improvements

- Real-time face mask detection using webcam.
- Face detection integration.
- Improve model performance.
- Deploy as a web application.
- Support multiple face detection.

## 👩‍💻 Author

**Sharika Ashraf PV**

GitHub: https://github.com/sharikaashraf0-png

---

⭐ If you find this project useful, consider giving it a star!
