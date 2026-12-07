# Project A: CNN from Scratch, CIFAR-10 Image Classifier

**Project declared: Project A (CNN from Scratch)**
Subject: Deep Learning, Practical Report 4 (PR 4)
Notebook: `DL_PR4A.ipynb` (also exported as `DL_PR4A.html`)

> Student: **YOUR NAME** | GRID: **YOUR GRID**

---

## 1. Dataset

**CIFAR-10** is loaded directly with `keras.datasets.cifar10.load_data()`, so no download is needed.

| Item | Detail |
|---|---|
| Images | 60,000 colour images, 32x32 pixels, RGB |
| Training set | 50,000 images (5,000 per class) |
| Test set | 10,000 images (1,000 per class) |
| Classes (10) | Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck |
| Preprocessing | Pixels divided by 255 (range 0 to 1), training labels one-hot encoded |

---

## 2. Topics Covered

### A1: Data Loading, EDA and Preprocessing
- Loaded CIFAR-10 and confirmed shapes `(50000, 32, 32, 3)` and `(10000, 32, 32, 3)`, labels 0 to 9, dtype `uint8`.
- Plotted a 5x10 grid of samples, 5 per class.
- Plotted the pixel histogram before and after normalisation.
- One-hot encoded the training labels, shape `(50000, 10)`.
- Wrote the CNN vs ANN comparison (spatial structure, translation invariance, weight sharing).

### A2: Convolution, Padding and Strides
- Manual convolution on a greyscale image with an edge-detection kernel using `scipy.signal.convolve2d`.
- VALID vs SAME padding, output shapes `(1, 30, 30, 8)` vs `(1, 32, 32, 8)`.
- Stride 1 vs stride 2, output shapes `(1, 32, 32, 8)` vs `(1, 16, 16, 8)`.
- 16 feature maps from a single `Conv2D` layer, shown in a 4x4 grid.

### A3: Pooling, Flatten and CNN Architecture
- MaxPooling vs AveragePooling on the feature maps (32x32 to 16x16).
- Flatten: `(None, 16, 16, 16)` to `(None, 4096)`.
- **LeNet-5** built to specification: **62,006** parameters, checked manually layer by layer.
- **Custom CNN** (stacked 3x3 convolutions, GlobalAveragePooling): **175,018** parameters, well under 2M.

### A4: Backpropagation in CNN and Training
- Markdown explanation of forward pass, gradient through MaxPool (max location switch), AveragePool and Flatten.
- Compiled with Adam and `categorical_crossentropy`.
- Trained with `EarlyStopping` (patience 10) and `ReduceLROnPlateau` (factor 0.5, patience 5).
- Training stopped at epoch 29 and the best weights were restored.
- Training curves plotted, with the stopping epoch marked.
- Test accuracy: **78.73%**.

### A5: Data Augmentation
- `ImageDataGenerator` (rotation, shifts, horizontal flip, zoom), showing the original plus 9 augmented versions of one image.
- CNN retrained with `ImageDataGenerator` (stopped at epoch 50).
- CNN retrained with Keras preprocessing layers `RandomFlip`, `RandomRotation`, `RandomZoom`, `RandomTranslation` (stopped at epoch 48).

### A6: Transfer Learning (MobileNetV2 feature extraction, fine-tuning, residual block)
- **Not completed.** `TODO` (add this section if Task A6 is finished).

---

## 3. Results

| Model | Augmentation | Transfer Learning | Parameters | Test Accuracy |
|---|---|---|---|---|
| LeNet-5 (built, not trained) | No | No | 62,006 | n/a |
| CNN from scratch | No | No | 175,018 | **78.73%** |
| CNN + ImageDataGenerator | Yes | No | 175,018 | **83.96%** |
| CNN + Keras augmentation layers | Yes | No | 175,018 | **76.71%** |
| MobileNetV2 feature extraction | n/a | Yes | n/a | not done (A6) |
| MobileNetV2 fine-tuned | n/a | Yes | n/a | not done (A6) |

**Observations**
- Augmentation with `ImageDataGenerator` improved test accuracy by about 5 points over the plain CNN (78.73% to 83.96%), and training and validation accuracy stayed closer together, which means less overfitting.
- The Keras-layer version scored lower (76.71%). Its rotation setting (`0.1` of a full turn, about 36 degrees) is stronger than the 15 degrees used in `ImageDataGenerator`, so it learned more slowly.
- The plain CNN overfit: training accuracy rose above 96% while validation accuracy stayed near 80%.

---

## 4. Plots

Saved in the `/plots` folder:

| Plot | File | Caption |
|---|---|---|
| Sample images | `plots/sample_grid.png` | 5 samples per CIFAR-10 class |
| Pixel histograms | `plots/histograms.png` | Before and after normalisation |
| Manual convolution | `plots/conv_demo.png` | Edge-detection kernel on a greyscale image |
| Feature maps | `plots/feature_maps.png` | 16 feature maps from one Conv2D layer |
| Pooling | `plots/pooling_*.png` | Before pooling, MaxPooling, AveragePooling |
| Training curves | `plots/training_curves.png` | Loss and accuracy of the plain CNN |
| Augmentation grid | `plots/augmentation_grid.png` | Original plus 9 augmented versions |

---

## 5. Video

Video explanation (face and screen, 5 to 10 minutes): **PASTE LINK HERE**

---

## 6. Tools Used

- Python 3, Jupyter Notebook
- TensorFlow / Keras
- NumPy, Matplotlib, SciPy
- scikit-learn (confusion matrix import)

---

## 7. How to Run

```
pip install -r requirements.txt
jupyter notebook DL_PR4A.ipynb
```

Then use **Kernel > Restart and Run All**.
