# MNIST Digit Recognizer

Recognizes handwritten digits using a neural network written in NumPy.



## Features

- Built from scratch in NumPy
- Achieves ~97% accuracy on the test set after 10 epochs
- Uses ReLU in the hidden layer and softmax in the output layer
- Visualizes images with Matplotlib's pyplot

## Installation

```bash
git clone https://github.com/Smiylee/neural_net_from_scratch
cd neural_net_from_scratch
pip install numpy matplotlib notebook
```

## Usage

```bash
jupyter notebook <your-notebook>.ipynb
```

Then choose **Run > Run All Cells** to train the network and see the predictions.

## How It Works
The program has two layers. The first layer uses ReLU as an activation function and uses softmax as the output function. It was trained on 60,000 images for 10 epochs in batches of 64, with the weights updated after every batch. Its accuracy was then measured on the datasets on 10,000 separate test images.
## What's Next

- Rewrite the network in PyTorch
- Use a convolutional neural network