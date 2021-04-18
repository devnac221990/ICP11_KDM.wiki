##CS5560 Knowledge Discovery Management

## In-Class Assignment #11

## Download the source code and make sure it is running at your end.

## Source Code:
## https://umkc.box.com/s/r4a5kgb3n2nfhtbhekpjh8bbnd8ryt5f

## Description:

### I learnt about the autoencoder and CNNmodel functions, how to use the TensorFlow and Keras libraries library for executing the CNN model. The installation of required python libraries Keras.models, Keras.datasets, Ipython. The datasets used for the CNN model and autoencoders are mnist handwritten digits dataset and the cifar10 dataset.

## Question: Download the data and source code from the following link and make sure the source code is running at your end.

## Screenshots of code and Data Analysis Tasks:

### Part 1: Loading the mnist dataset and creating a training and testing split into 80:20 ratio. Downloading the source code and reviews.csv file from the link provided in the ICP document. Run the provided source code and mount the google drive in google colab. The dataset used is an mnist dataset consisiting of handwritten digits. Training set of 60000 samples and a test set of 10000 samples.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/1.%20load%20dataset%20train%20and%20test.JPG?raw=true)

### Part 2: Create an encoder with input size of 784 and encoding size of 64. The autoencoder created will reduce the input from 784 -> 512 -> 256 -> 128 -> 64 and expand it back to 64 -> 128 -> 256 -> 512 -> 784.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/2.%20create%20encoder.JPG?raw=true)

### Part 3: Train the model and make a prediction. We train the model and then make the prediction First we build and train the model. Then we use the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. Now we encode and decode the test set to see how well model is performing.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/3.%20train%20the%20model.JPG?raw=true)

### Part 4: Prediction on the test images

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/4.%20decoder.JPG?raw=true)

### Part 5: Visualize the results

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/5.%20visualize.JPG?raw=true)

### Part 6: The CNN model will be created for mnist dataset which is 28*28 and contains a grayscale digit. Before we begin, we’ll normalize the image pixel values from [0, 255] to [-0.5, 0.5]. This will make our network easier to train (using smaller, centered values usually leads to better results). We’ll also reshape each image from (28, 28) to (28, 28, 1) because Keras requires the third dimension. (1 stands for color scheme, which is grey scale in this case).

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/6.%20CNN%20mnist.JPG?raw=true)

### Part 7: Compile the model.Keras model is either built using the Sequential class, which represents a linear stack of layers, or the functional Model class, which is more customizable. We’ll be using the simpler Sequential model, since our CNN will be a linear stack of layers. The num_filters, filter_size, and pool_size are the variables that we set the hyperparameters for our CNN.
14. The output Softmax layer has 10 nodes, one for each class.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/7.%20compile%20model.JPG?raw=true)

### Part 8: Train the model for 30 epochs

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/8.%20train%20the%20model.JPG?raw=true)

### Part 9: Make a prediction using the model.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/mnist%20dataset/9.%20prediction.JPG?raw=true)

## Question: ICP description of the task you were performing.

### 1. Downloading the source code and reviews.csv file from the link provided in the ICP document
### 2. Run the provided source code and mount the google drive in google colab.
### 3. The dataset used is an mnist dataset consisiting of handwritten digits. Training set of 60000 samples and a test set of 10000 samples.
### 4. We import the libraries and rescale the images from 0 - 255 to 0 -1 and flatten them out.
### 5. After loading the dataset we check the shape of X_train and X_test. Since this is a type of unsupervised learning we don't have Y_train and Y_test.
### 6. We give the input size of the data which is 784 and encoding size of 64.
### 7. Create autoencoder and use ReLU activation functions. We create constants for our input size and our encoding size and reduce our input from 784 -> 512 -> 256 -> 128 -> 64, for encoder path followed by expanding it it back up 64 -> 128 -> 256 -> 512 -> 784, for decoder path.
### 8. We train the model and then make the prediction First we build and train the model. Then we use the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. Now we encode and decode the test set to see how well model is performing.
### 9. We visualize the results.
## CNN model
### 10. Each image in the MNIST dataset is 28x28 and contains a centred, grayscale digit. Our CNN will take an image and output one of 10 possible classes (one for each digit).
### 11. We import all the necessary libraries.
### 12. Before we begin, we’ll normalize the image pixel values from [0, 255] to [-0.5, 0.5]. This will make our network easier to train (using smaller, centered values usually leads to better results). We’ll also reshape each image from (28, 28) to (28, 28, 1) because Keras requires the third dimension. (1 stands for color scheme, which is grey scale in this case).
### 13. Keras model is either built using the Sequential class, which represents a linear stack of layers, or the functional Model class, which is more customizable. We’ll be using the simpler Sequential model, since our CNN will be a linear stack of layers. The num_filters, filter_size, and pool_size are the variables that we set the hyperparameters for our CNN.
### 14. The output Softmax layer has 10 nodes, one for each class.
### 15. The loss function. Since we’re using a Softmax output layer, we’ll use the Cross-Entropy loss. Keras distinguishes between binary_crossentropy (2 classes) and categorical_crossentropy (>2 classes), so we’ll use the latter.
### 16. Keras expects the training targets to be 10-dimensional vectors, since there are 10 nodes in our Softmax output layer. Our train_labels and test_labels arrays contain single integers representing the class for each image For example:  2 would become [0, 0, 1, 0, 0, 0, 0, 0, 0, 0] (it’s zero-indexed)
### 17. We train the CNN model for 30 epochs.
### 18. Predict the images classes for the first five images.
### 19. Print the models prediction and check the predictions with the real images. which are same in our result.



