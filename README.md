# 🧠 Project 4 – Deep Learning

## 🚀 Project A: CNN from Scratch – CIFAR-10 Image Classification

This project focuses on understanding Convolutional Neural Networks (CNNs) from scratch using Python, TensorFlow and Keras. It covers image preprocessing, convolution operations, padding, strides, feature maps and pooling techniques.

## 🛠️ Technologies & Libraries Used

- 🐍 Python
- 🧠 TensorFlow
- 🔥 Keras
- 🔢 NumPy
- 📊 Matplotlib
- 🖼️ SciPy

## 📂 Dataset – CIFAR-10

The CIFAR-10 dataset is used for image classification.

- 50,000 training images
- 10,000 testing images
- 10 different image classes
- Image size: 32 × 32 pixels
- RGB colour images

### 🏷️ Classes

1. ✈️ Airplane
2. 🚗 Automobile
3. 🐦 Bird
4. 🐱 Cat
5. 🦌 Deer
6. 🐶 Dog
7. 🐸 Frog
8. 🐴 Horse
9. 🚢 Ship
10. 🚚 Truck

---

## 📌 Tasks Completed

### 🔹 Task A1: Data Loading, EDA & Preprocessing

- Loaded the CIFAR-10 dataset using Keras.
- Checked training and testing dataset shapes.
- Identified unique class labels and data types.
- Displayed 5 sample images from each class.
- Visualised pixel value distributions using histograms.
- Normalised image pixel values between 0 and 1.
- Applied One-Hot Encoding to training labels.

### 🔹 Task A2: Convolution Operation, Padding & Strides

- Converted an RGB image into grayscale.
- Created a 3 × 3 edge detection kernel.
- Applied convolution using `convolve2d()`.
- Compared the original grayscale image with the convolved output.
- Explored VALID and SAME padding.
- Visualised zero padding using NumPy.
- Implemented convolution with different strides.
- Created a Conv2D layer with 16 filters.
- Extracted and displayed 16 feature maps in a 4 × 4 grid.

### 🔹 Task A3: Pooling, MaxPooling, Flatten & CNN Architecture

- Implemented `MaxPooling2D(2,2)` after the convolution layer.
- Checked the output shape after MaxPooling.

**Output Shape:**
- Before MaxPooling: `(1, 32, 32, 16)`
- After MaxPooling: `(1, 16, 16, 16)`

---

## 📚 Key Concepts Learned

- Image preprocessing and normalisation
- One-Hot Encoding
- Grayscale conversion
- Convolution and kernels
- VALID and SAME padding
- Strides in CNN
- Feature map visualisation
- Max Pooling

## 🎯 Project Objective

The main objective is to understand how CNN layers work, how image features are extracted, and how different operations reduce image dimensions while retaining useful information.
