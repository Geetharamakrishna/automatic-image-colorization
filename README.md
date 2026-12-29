# Automatic Image Colorization using U-Net

## Overview
This project converts grayscale (black and white) images into color images using a deep learning model called U-Net.

## Dataset
CIFAR-10 dataset. Color images are converted to grayscale and used as input, and the original color images are used as output.

## Model
- U-Net architecture with encoder and decoder
- Skip connections to preserve image details
- Loss function: Mean Squared Error (MSE)
- Optimizer: Adam

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

## Results
The model learned to predict colors from grayscale images. The training loss decreased from 0.018 to 0.0048. Colors are light because the dataset images are small (32x32) and limited. With a larger dataset and more training, results will improve.

## How to Run
Open `Image_Colorization_UNet.ipynb` in Google Colab and run all cells.
