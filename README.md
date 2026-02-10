# MNIST Digit Generation using DCGAN

This project implements a Deep Convolutional Generative Adversarial Network (DCGAN) to generate realistic handwritten digits using the MNIST dataset. The model consists of a Generator that creates images from random noise and a Discriminator that learns to distinguish between real and fake images.

## 📌 Project Overview
- **Dataset**: MNIST (Handwritten Digits)
- **Model Architecture**: Deep Convolutional GAN (DCGAN)
- **Framework**: TensorFlow / Keras
- **Goal**: Train a generator to produce recognizable digit images starting from random noise vectors.

## 🛠️ Dependencies
To run this project, you will need the following libraries:

- Python 3.x
- TensorFlow
- NumPy
- Matplotlib

You can install the required packages using pip:
example
```bash
pip install tensorflow numpy matplotlib
```

## 🚀 How to Run
1.Clone the repository:
```bash
git clone [https://github.com/AdityaPharswan/MNIST-DCGAN.git](https://github.com/AdityaPharswan/MNIST-DCGAN.git)
cd MNIST-DCGAN
```
2.Open the Notebook: You can run the project using Jupyter Notebook or Google Colab.
```bash
jupyter notebook mnist_gan_.ipynb
```
3.Train the Model: Execute the cells in the notebook to load the data, build the models, and start the training process. By default, the model trains for 50 epochs.


##🧠 Model Architecture
Generator
The generator takes a random noise vector (seed) as input and upsamples it using Conv2DTranspose layers to produce a 28x28x1 grayscale image.

Input: Random noise vector (shape: 100)

Layers: Dense, BatchNormalization, LeakyReLU, Conv2DTranspose

Activation: tanh (for the final output layer)

Discriminator
The discriminator is a Convolutional Neural Network (CNN) that classifies images as real (from the dataset) or fake (generated).

Input: Image (shape: 28x28x1)

Layers: Conv2D, LeakyReLU, Dropout, Flatten, Dense

Output: Single probability score (Real vs. Fake)

📊 Results
As training progresses, the generator learns to create increasingly clear digit images.

Epoch 1: Random noise.

Epoch 50: Recognizable handwritten digits.

The final trained generator model is saved as generator_model.keras.
