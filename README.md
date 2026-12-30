# MNIST Digit Recognizer

Recognizes handwritten digits using a neural network written in NumPy.



## Features

- Written from scratch in NumPy
- Achieved ~97% accuracy on the test set after 10 epochs 
- Uses Matplotlib's pyplot to visualize images
- Uses ReLU in its first hidden layer and uses Softmax as the output layer. 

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
The program has two layers. The first layer uses ReLU as an activation function and uses softmax as the output function. It was trained on 60,000 images during the training process and was tested. Its accuracy was verified on the datasets on 10,000 images afterwards. Initially, during training, the dataset was split into batches of 64 and was run for 10 epochs. After every batch, the weights were updated. Then the updated weights were used to verify its accuracy. 

## What's Next

- Rewrite the network in PyTorch
- Use a convolutional neural network