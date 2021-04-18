## Perform the following:
## 1) Use the source code for CNN and run it on a different data set and report the following:
## a) accuracy of the model

## Description:

### I learnt about the autoencoder and CNNmodel functions, how to use the TensorFlow and Keras libraries library for executing the CNN model. The installation of required python libraries Keras.models, Keras.datasets, Ipython. The datasets used for the CNN model and autoencoders are mnist handwritten digits dataset and the cifar10 image dataset. The mnist database of handwritten digits. The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.


## Screenshots of code and Data Analysis Tasks:

### Part 1: Loading the cifar10 dataset and creating training and testing split into 80:20 ratio. The dataset used is a cifar10 dataset consisting of images. The training set consists of 50000 samples and a test set of 10000 samples.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/1.%20step%201.JPG?raw=true)

## Question: Make a prediction using the model.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/11.%20model%20prediction%20and%20accuracy.JPG?raw=true)

## Question: a) accuracy of the model

## ICP description of the task you were performing.
### Keras model is either built using the Sequential class, which represents a linear stack of layers, or the functional Model class, which is more customizable. We’ll be using the simpler Sequential model, since our CNN will be a linear stack of layers. The num_filters, filter_size, and pool_size are the variables that we set the hyperparameters for our CNN.
### The output Softmax layer has 10 nodes, one for each class.
### The loss function. Since we’re using a Softmax output layer, we’ll use the Cross-Entropy loss. Keras distinguishes between binary_crossentropy (2 classes) and categorical_crossentropy (>2 classes), so we’ll use the latter.
### Keras expects the training targets to be 10-dimensional vectors, since there are 10 nodes in our Softmax output layer. Our train_labels and test_labels arrays contain single integers representing the class for each image For example:  2 would become [0, 0, 1, 0, 0, 0, 0, 0, 0, 0] (it’s zero-indexed)
### We train the CNN model for 20 epochs. After training, we predict the images classes for the first five images.
### Finally we print the models prediction and check the predictions with the real images which are same in our result.

## The accuracy of the model is 70.3%



