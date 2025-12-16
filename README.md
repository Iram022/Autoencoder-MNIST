## Autoencoder on MNIST – Image Reconstruction
*Project Overview*

This project implements a basic autoencoder using Keras to learn compressed representations of handwritten digit images from the MNIST dataset. The trained model reconstructs input images, and the reconstructed outputs are visually compared with the original images.


#### *Concept Used*

Unsupervised Learning

Autoencoders

Dimensionality Reduction

Image Reconstruction


#### *Dataset*

MNIST Dataset

60,000 training images

10,000 test images

Image size: 28 × 28 (flattened to 784 features)

Loaded directly using tensorflow.keras.datasets

#### *Tech Stack*

Python

TensorFlow / Keras

NumPy

Matplotlib


#### *Methodology*

Load and normalize MNIST images

Flatten images into vectors

Build an autoencoder with:

Encoder: compresses input

Decoder: reconstructs original image

Train the model using Mean Squared Error loss

Visualize and compare original vs reconstructed images

#### *Results*

The autoencoder successfully reconstructs digit images

Minor loss of detail due to compression

Demonstrates effective feature learning in an unsupervised manner

#### *Sample Output*

Top row: Original images
Bottom row: Reconstructed images

#### *How to Run*
pip install tensorflow matplotlib numpy


#### Run the notebook:

jupyter notebook DL_Practical_07.ipynb

#### *Future Improvements*

Implement a denoising autoencoder

Add convolutional autoencoder

Plot training and validation loss curves
