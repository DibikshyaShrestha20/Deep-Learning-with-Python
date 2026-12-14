# Deep Learning with Python

This is my practice repository for learning deep learning with Python. I made these notebooks while following the **100 Days of Deep Learning** playlist by CampusX (Nitish Singh) on YouTube.

Playlist: [100 Days of Deep Learning - CampusX](https://www.youtube.com/watch?v=2dH_qjc9mFg&list=PLKnIA16_RmvYuZauWaPlRTC54KxSNLtNn)

The notebooks cover the basics of neural networks: building a simple network in Keras, writing backpropagation by hand, and two common training problems (overfitting and vanishing gradients). Some code comments are in Nepali, written as notes to myself while learning.

## Notebooks

| Notebook | Topic | What it does |
|----------|-------|--------------|
| `MNIS_Dataset_Classification.ipynb` | First neural network | Classifies handwritten digits (MNIST) with a simple Keras network |
| `backpropagation_regression.ipynb` | Backpropagation (regression) | Builds a small network from scratch in NumPy to predict salary (LPA) from CGPA and profile score, then repeats it in Keras |
| `backpropagation_classification.ipynb` | Backpropagation (classification) | Same small network with sigmoid activation to predict whether a student gets placed |
| `dropout_notebook.ipynb` | Dropout (regression) | Compares a regression model with and without dropout |
| `dropout_classification_example.ipynb` | Dropout (classification) | Compares decision boundaries with and without dropout |
| `vanishing_gradient.ipynb` | Vanishing gradient | Shows how weights barely change in a deep network with sigmoid, and how ReLU fixes it |

## Notebook Details

### MNIST Digit Classification

- Dataset: MNIST (60,000 training and 10,000 test images, 28 x 28 pixels)
- Pixel values scaled to 0-1 by dividing by 255
- Model: Flatten, Dense(128, ReLU), Dense(10, Softmax)
- Loss: sparse categorical cross-entropy, optimizer: Adam, 10 epochs
- Test accuracy: **97.56%**

### Backpropagation from Scratch

Uses a tiny dataset of 4 students to show how backpropagation updates weights step by step. Network shape: 2 inputs, 2 hidden neurons, 1 output.

- Regression: linear activation, mean squared error loss, predicts package (LPA)
- Classification: sigmoid activation, binary cross-entropy loss, predicts placed or not placed
- Functions written by hand: parameter initialization, forward pass and weight update
- The regression notebook ends by building the same network in Keras with the same starting weights, to compare with the manual version

### Dropout

Shows how dropout reduces overfitting.

- Regression: a model with two hidden layers of 128 neurons is trained on 20 points, with and without dropout (0.2)

  | Model | Train MSE | Test MSE |
  |-------|-----------|----------|
  | Without dropout | 0.0046 | 0.0461 |
  | With dropout | 0.0119 | 0.0375 |

  The model without dropout fits the training data better but does worse on the test data. Dropout gives a smoother curve and a lower test error.

- Classification: the same idea on a 2D dataset, using decision region plots (mlxtend) to compare the models with and without dropout (0.5)

### Vanishing Gradient

- Dataset: `make_moons` from scikit-learn (250 points)
- Compares a network with sigmoid activations to a deeper network with ReLU activations
- Measures how much the first layer weights change after 100 epochs
- With sigmoid, the first layer weights barely change (the gradient becomes very small). With ReLU, they change much more.

## Requirements

- Python 3
- TensorFlow / Keras
- NumPy, pandas, matplotlib
- scikit-learn
- mlxtend (for decision region plots)

## Credits

All topics and most of the code follow the **100 Days of Deep Learning** playlist by Nitish Singh (CampusX). Thanks to CampusX for making this course free on YouTube.

- YouTube: [CampusX](https://www.youtube.com/@campusx-official)
- Official course code: [campusx-official/100-days-of-deep-learning](https://github.com/campusx-official/100-days-of-deep-learning)

This repository is for my own learning and practice.

## Author

Dibikshya Shrestha
