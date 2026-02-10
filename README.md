# 🧠 MNIST Digit Generation using DCGAN

This project implements a **Deep Convolutional Generative Adversarial Network (DCGAN)** to generate realistic handwritten digits using the **MNIST dataset**. The model consists of:

* A **Generator** that creates images from random noise
* A **Discriminator** that learns to distinguish between real and fake images

---

## 📌 Project Overview

* **Dataset:** MNIST (Handwritten Digits)
* **Model Architecture:** DCGAN
* **Framework:** TensorFlow / Keras
* **Goal:** Generate realistic handwritten digit images from random noise

---

## 🛠️ Dependencies

To run this project, install the following libraries:

* Python 3.x
* TensorFlow
* NumPy
* Matplotlib

### Installation

```bash
pip install tensorflow numpy matplotlib
```

---

## 🚀 How to Run

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/AdityaPharswan/MNIST-DCGAN.git
cd MNIST-DCGAN
```

### 2️⃣ Open the Notebook

You can run the project using **Jupyter Notebook** or **Google Colab**:

```bash
jupyter notebook mnist_gan_.ipynb
```

### 3️⃣ Train the Model

Run all the cells in the notebook to:

* Load the dataset
* Build the Generator and Discriminator
* Train the GAN

By default, the model trains for **50 epochs**.

---

## 🧠 Model Architecture

### 🔹 Generator

The generator converts random noise into digit images.

* **Input:** Random noise vector (100-dimensional)
* **Layers:**

  * Dense
  * BatchNormalization
  * LeakyReLU
  * Conv2DTranspose
* **Output Size:** 28 × 28 × 1
* **Activation (Final Layer):** `tanh`

---

### 🔹 Discriminator

The discriminator classifies images as real or fake.

* **Input:** 28 × 28 × 1 grayscale image
* **Layers:**

  * Conv2D
  * LeakyReLU
  * Dropout
  * Flatten
  * Dense
* **Output:** Probability score (Real / Fake)

---

## 📊 Results

As training progresses, the generator improves its output quality.

| Epoch | Output Quality |
| ----- | -------------- |
| 1     | Random Noise   |
| 50    | Clear Digits   |

After training, the generator is saved as:

```bash
generator_model.keras
```

---

## 📁 Project Structure

```
MNIST-DCGAN/
│
├── mnist_gan_.ipynb
├── generator_model.keras
├── README.md
└── requirements.txt (optional)
```

---

## 🎯 Future Improvements

* Train for more epochs for better quality
* Add conditional GAN (cGAN) support
* Improve image resolution
* Deploy using Streamlit or Flask

---

If you want, I can also help you:

✅ Add sample output images
✅ Create `requirements.txt`
✅ Optimize this for recruiters
✅ Make a project report

Just tell me 👍
