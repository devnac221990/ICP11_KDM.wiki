## Perform the following:
## 1) Use the source code for CNN and run it on a different data set and report the following:

## Description:

### I learnt about the autoencoder and CNNmodel functions, how to use the TensorFlow and Keras libraries library for executing the CNN model. The installation of required python libraries Keras.models, Keras.datasets, Ipython. The datasets used for the CNN model and autoencoders are mnist handwritten digits dataset and the cifar10 image dataset. The mnist database of handwritten digits. The CIFAR-10 dataset consists of 60000 32x32 colour images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.


## Screenshots of code and Data Analysis Tasks:

### Part 1: Loading the cifar10 dataset and creating training and testing split into 80:20 ratio. The dataset used is a cifar10 dataset consisting of images. The training set consists of 50000 samples and a test set of 10000 samples.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/1.%20step%201.JPG?raw=true)

### Part 2: Create an encoder with input size of 784 and encoding size of 64. The autoencoder created will reduce the input from 3072 -> 1536 -> 768 -> 384 -> 128 and expand it back to  128 -> 384 -> 784 -> 1536 -> 3072.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/2.%20step%202.JPG?raw=true)

### Part 3: Train the model and make a prediction. We train the model and then make the prediction First we build and train the model. Then we use the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. Now we encode and decode the test set to see how well the model is performing.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/3.%20step%203.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/4.%20step%204.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/5.%20step%205%20decoder.JPG?raw=true)

### Part 4: Prediction on the test images

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/5.%20step%205%20decoder.JPG?raw=true)

### Part 5: Visualize the results

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/6.%20step%206%20visualize.JPG?raw=true)

### Part 6: The CNN model will be created for cifar10 dataset which is 32*32 and contains a RGB color scheme. Before we begin, we’ll normalize the image pixel values from [0, 255] to [-0.5, 0.5]. This will make our network easier to train (using smaller, centered values usually leads to better results). We’ll also reshape each image from (32, 32, 3) because Keras requires the third dimension. (3 stands for color scheme, which is grey RGB in this case).

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/7.%20step%207%20cifar%2010%20image.JPG?raw=true)

### Part 7: Compile the model.Keras model is either built using the Sequential class, which represents a linear stack of layers, or the functional Model class, which is more customizable. We’ll be using the simpler Sequential model, since our CNN will be a linear stack of layers. The num_filters, filter_size, and pool_size are the variables that we set the hyperparameters for our CNN.
14. The output Softmax layer has 10 nodes, one for each class.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/7.%20step%207%20cifar%2010%20image.JPG?raw=true)

### Part 8: Train the model for 30 epochs

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/8.%20step%208%20model%20sequential.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/9.%20step%209%20model%20summary.JPG?raw=true)
![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/10%20step%2010%20model%20compile.JPG?raw=true)

### Part 9: Make a prediction using the model.

![Alt text](https://github.com/devnac221990/ICP11_KDM/blob/main/Screenshots/cifar10%20dataset/11.%20model%20prediction%20and%20accuracy.JPG?raw=true)

## Question: ICP description of the task you were performing.

### 1. Downloading the source code and reviews.csv file from the link provided in the ICP document
### 2. Run the provided source code and mount the google drive in google colab.
### 3. The dataset used is a cifar10 dataset consisting of handwritten digits. A training set of 50000 samples and a test set of 10000 samples.
### 4. We import the libraries and rescale the images from 0 - 255 to 0 -1 and flatten them out.
### 5. After loading the dataset we check the shape of X_train and X_test. Since this is a type of unsupervised learning we don't have Y_train and Y_test.
### 6. We give the input size of the data which is 3072 and encoding size of 128.
### 7. Create autoencoder and use ReLU activation functions. We create constants for our input size and our encoding size and reduce our input from 072 -> 1536 -> 768 -> 384 -> 128, for encoder path followed by expanding it it back up 128 -> 384 -> 784 -> 1536 -> 3072, for decoder path.
### 8. We train the model and then make the prediction First we build and train the model. Then we use the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. Now we encode and decode the test set to see how well model is performing.
### 9. We visualize the results.
## CNN model
### 10. Each image in the cifar10 dataset is 32x32 and contains RGB colour scheme. Our CNN will take an image and output one of 10 possible classes (one for each image class). The datset has images which can be classified into 10 different classes
### 11. We import all the necessary libraries.
### 12. Before we begin, we’ll normalize the image pixel values from [0, 255] to [-0.5, 0.5]. This will make our network easier to train (using smaller, centered values usually leads to better results). We’ll also reshape each image to (32, 32, 3) because Keras requires the third dimension. (3 stands for color scheme, which is RGB in this case).
### 13. Keras model is either built using the Sequential class, which represents a linear stack of layers, or the functional Model class, which is more customizable. We’ll be using the simpler Sequential model, since our CNN will be a linear stack of layers. The num_filters, filter_size, and pool_size are the variables that we set the hyperparameters for our CNN.
### 14. The output Softmax layer has 10 nodes, one for each class.
### 15. The loss function. Since we’re using a Softmax output layer, we’ll use the Cross-Entropy loss. Keras distinguishes between binary_crossentropy (2 classes) and categorical_crossentropy (>2 classes), so we’ll use the latter.
### 16. Keras expects the training targets to be 10-dimensional vectors, since there are 10 nodes in our Softmax output layer. Our train_labels and test_labels arrays contain single integers representing the class for each image For example:  2 would become [0, 0, 1, 0, 0, 0, 0, 0, 0, 0] (it’s zero-indexed)
### 17. We train the CNN model for 20 epochs.
### 18. Predict the images classes for the first five images.
### 19. Print the models prediction and check the predictions with the real images. which are same in our result.



