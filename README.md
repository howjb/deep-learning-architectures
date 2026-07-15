# Deep Learning Architectures: MLP, CNN, and RNN

## Overview

This project explores different deep learning architectures and how they are used for real-world applications. The goal was to build, train, and evaluate neural network models using TensorFlow/Keras.

The project includes:

- Multilayer Perceptron (MLP) for handwritten digit classification
- Convolutional Neural Network (CNN) for image classification
- Recurrent Neural Network (RNN/LSTM) for sentiment analysis
- A discussion of how deep learning models are used in real-world tasks

The experiments were completed using Google Colab and TensorFlow/Keras.

---

# Part A: Multilayer Perceptron (MLP)

## Dataset

The MLP model uses the **MNIST handwritten digit dataset**.

Dataset link:
https://www.tensorflow.org/datasets/catalog/mnist

The dataset contains 70,000 grayscale images of handwritten digits from 0 to 9. Each image is 28×28 pixels.

## Model Architecture

The MLP model contains:

- Input layer: 784 features (flattened image pixels)
- Hidden layer: 128 neurons with ReLU activation
- Output layer: 10 neurons with Softmax activation

Before training, the pixel values were normalized between 0 and 1.

## Results

The model achieved:

**Test Accuracy: approximately 97.4%**

The results show that a simple neural network can effectively recognize handwritten digits.

## Visualization

Training and validation accuracy/loss were plotted to observe model performance during training.

---

# Part B: Convolutional Neural Network (CNN)

## Dataset

The CNN model uses the **Fashion-MNIST dataset**.

Dataset link:
https://www.tensorflow.org/datasets/catalog/fashion_mnist

The dataset contains 70,000 grayscale images of clothing items divided into 10 categories:

- T-shirt/top
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle boot

## Model Architecture

The CNN model contains:

- Convolutional layer to detect image features
- Max pooling layer to reduce image size
- Flatten layer
- Fully connected hidden layer
- Softmax output layer for classification

CNNs are especially useful for images because they automatically learn features such as edges, shapes, and patterns.

## Results

The CNN achieved:

**Test Accuracy: approximately 90.7%**

A confusion matrix was created to analyze classification performance.

The model performed well overall, but some mistakes occurred between similar clothing categories, such as shirts and T-shirts.

## Visualization

The project displays:

- Correctly classified images
- Incorrectly classified images

These examples help understand where the model performs well and where improvements could be made.

---

# Part C: Recurrent Neural Network (RNN/LSTM)

## Dataset

The RNN model uses the **IMDB movie review dataset**.

Dataset link:
https://www.tensorflow.org/datasets/catalog/imdb_reviews

The dataset contains movie reviews labeled as:

- Positive
- Negative

The goal was to predict whether a review represents a positive or negative opinion.

## Model Architecture

The LSTM model contains:

- Embedding layer to convert words into numerical representations
- LSTM layer to learn word sequences and context
- Dense output layer with sigmoid activation for binary classification

## Results

The model achieved:

**Test Accuracy: approximately 85.7%**

The LSTM was able to learn patterns in text and identify sentiment from movie reviews.

---

# Real-World Applications

## MLP Applications

MLP models can be used for:

- Basic classification problems
- Customer prediction systems
- Financial forecasting
- Pattern recognition

## CNN Applications

CNNs are widely used in:

- Medical image analysis
- Face recognition
- Self-driving cars
- Object detection
- Quality inspection in manufacturing

## RNN/LSTM Applications

RNNs are useful for sequential data such as:

- Sentiment analysis
- Language translation
- Chatbots
- Speech recognition
- Text prediction

---

# Reflection

## Which architecture was most effective?

The CNN model was the most effective architecture for image classification because it was designed specifically to process image data. The convolution layers automatically learned important visual features, allowing the model to classify clothing images accurately.

The MLP also performed well on handwritten digits, but it does not understand spatial relationships between pixels as effectively as CNNs.

The LSTM model was useful for text classification because it can remember relationships between words and understand the order of information in a sentence.

---

## Challenges

Some challenges during this project included:

- Understanding how different neural network architectures work
- Preparing datasets in the correct format
- Managing input shapes for different models
- Training time for CNN and LSTM models
- Understanding classification errors using confusion matrices

One important lesson was that each architecture is designed for a specific type of data. Choosing the correct model architecture can greatly improve performance.

---

# Conclusion

This project demonstrated how different deep learning architectures solve different types of problems.

- MLPs work well for simple classification tasks.
- CNNs are powerful for image-based problems.
- RNNs/LSTMs are effective for sequential and text data.

Deep learning models are widely used today in areas such as healthcare, artificial intelligence assistants, computer vision, and natural language processing.

---

# Technologies Used

- Python
- TensorFlow
- Keras
- Google Colab
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn

---

# Repository Contents
