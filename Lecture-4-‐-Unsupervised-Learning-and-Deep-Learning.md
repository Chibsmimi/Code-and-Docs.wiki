# Lecture 4

## Applied Statistical Analysis
"Applied statistical analysis refers to the use of statistical method sand techniques to analyze real-world data in order to make in formed decisions, draw conclusions, and solve practical problems. It involves the application of statistical principles to various fields such as science, engineering, business, healthcare, social sciences, and more. The primary goal of applied statistical analysis is to extract meaningful information from data, uncover patterns and trends, test hypotheses, and make predictions or recommendations based on the data."

"Applied statistics is the root of data analysis. The practice of applied statistics involves analyzing data to help define and determine business needs. Modern workplaces are overwhelmed with big data and are looking for statisticians, data analysts, data scientists, and other professionals with applied statistics knowledge who can organize, analyze, and use data to solve real-world problems."

### Key Aspects
* Data Collection
* Data Cleaning and Preprocessing
* Descriptive Statistics
* Exploratory Data Analysis
* Inferential Statistics
* Regression Analysis
* Data Visualization
* Interpretation and Reporting

![image](https://github.com/user-attachments/assets/0c3f22c5-ced0-4514-a870-ffe690686afe)

## Correlation
Correlation is a statistical measure that describes the extent to which two variables change together (i.e., their relationship). 
* 1 is a perfect positive correlation
* 0 means there is no correlation
* -1 is a perfect negative correlation

Correlation (a linear relationship): is important because we want to include features that have the right strength and direction (i.e., features that are correlated with the target)

![image](https://github.com/user-attachments/assets/0da2282a-181e-49e2-b136-d8cfa559f999)

## ROC - Receiver Operating Characteristic
ROC stands for Receiver Operating Characteristic. It's a graphical plot that illustrates the diagnostic ability of a binary classifier system as its discrimination threshold is varied.
* True Positive Rate (TPR) or Sensitivity: This is plotted on the y-axis. It represents the proportion of actual positives correctly identified by the model (e.g., the percentage of cryptojacking cases correctly detected).
* False Positive Rate (FPR): This is plotted on the x-axis. It represents the proportion of actual negatives incorrectly identified as positives (e.g., the percentage of normal cases incorrectly flagged as cryptojacking).

The ROC curve shows the trade-off between sensitivity and specificity (1 - FPR). A model with a curve closer to the top-left corner indicates a better performance, as it shows a higher true positive rate with a lower false positive rate.
The area under the ROC curve (AUC) is often used as a single metric to summarize the model's performance. An AUC of 1.0 represents a perfect model, while an AUC of 0.5 suggests no discrimination, akin to random guessing.

![image](https://github.com/user-attachments/assets/608b2184-545e-439a-828b-f27f26d16b89)

Unsupervised learning for image processing involves analyzing and extracting patterns from images without using labeled data. Unlike supervised learning, where models are trained on labeled datasets (i.e., images with corresponding labels), unsupervised learning works with unlabeled data, discovering hidden structures and relationships in the data. Here are some common techniques and their applications in image processing:

### Clustering
Technique: Clustering algorithms like K-means, hierarchical clustering, and DBSCAN group similar images or regions within images into clusters based on pixel intensity, color, texture, or other features.

**Applications**
* Image segmentation (dividing an image into meaningful segments)
* Organizing large image datasets by grouping similar images together
* Anomaly detection in images by identifying clusters of unusual patterns


### Dimensionality reduction
Technique: Techniques like Principal Component Analysis (PCA), t-Distributed Stochastic Neighbor Embedding (t-SNE), and autoencoders reduce the dimensionality of image data while preserving important information.

**Applications**
* Image compression by reducing the size of image data
* Visualization of high-dimensional image data in 2D or 3D space
* Feature extraction for downstream tasks like classification or clustering

### Autoencoders
An autoencoder is a type of neural network used to learn efficient representations of data, often for the purpose of dimensionality reduction or feature learning. It consists of an encoder that compresses the image into a latent space and a decoder that reconstructs the image from this space.

**Applications**
* Image denoising by training autoencoders to reconstruct clean images from noisy ones
* Anomaly detection by comparing the input image with its reconstruction
* Generating new images by sampling from the latent space

![image](https://github.com/user-attachments/assets/d71b062d-bf50-4d4d-9855-b2e25ee70d56)

![image](https://github.com/user-attachments/assets/0c3ce203-2a65-4e70-9d8f-1b76f4ba197e)

### Generative models
Models like Generative Adversarial Networks (GANs) and Variational Autoencoders (VAEs) generate new images that resemble the original data by learning the underlying distribution of the image data.

**Applications**
* Image synthesis to create new, realistic images
* Data augmentation to generate additional training data for supervised learning tasks
* Style transfer by altering the appearance of images to match a desired style

### Self-organizing maps (SOMs)
SOMs are a type of neural network that map high-dimensional image data onto a lower-dimensional grid while preserving the topological structure of the data.

**Applications**
* Visualizing patterns in image datasets
* Clustering similar images
* Dimensionality reduction for feature extraction

### Benefits
* No Label Dependency: Unsupervised learning doesn't rely on labeled data, making it useful in scenarios where labeling is expensive or impractical.
* Exploratory Analysis: It helps in exploring and understanding the underlying structure of image data, leading to insights that may not be apparent with supervised learning.
* Feature Learning: It can discover useful features or representations of images that can be used in other tasks like classification, object detection, or segmentation.

Unsupervised learning for image processing is a powerful approach for tasks where labeled data is scarce, expensive, or unavailable. It is widely used in exploratory data analysis, feature extraction, and anomaly detection in various image processing applications.

## Breakdown of the components in our architecture (Example)
1. Load the MNIST dataset. The MNIST dataset is a classic dataset used for training various image processing systems. It consists of handwritten digits from 0 to 9.
1. Normalize the data. Normalization scales the data to a standard range, usually [0, 1], which helps improve the performance and convergence of neural networks.
1. Reshape data for CNN (28x28x1) and RNN (28 timesteps, 28 features):
> For CNN, the MNIST images are reshaped to have a single channel (grayscale) with dimensions 28x28.
> For RNN, the data is reshaped to 28 timesteps, each with 28 features. This transformation considers each row of the image as a timestemp and each pixel in that row as a feature.
4. Build CNN and RNN based autoencoder models with encoder & decoder:
> CNN-based autoencoder. Uses convolutional layers in the encoder and decoder parts to learn spatial features from the images.
> RNN-based autoencoder. Uses RNN layers (or LSTM layers) to capture temporal dependencies in the image data. In this case, LSTM autoencoders are also mentioned, which use LSTM cells for encoding and decoding.
5. Reconstruct images using both models. After training, the autoencoders will reconstruct the input images. The CNN autoencoder will output reconstructed images based on learned spatial features, and the RNN autoencoder will output images based on learned temporal features.
6. Plot original and reconstructed images:
> Display original: Shows the original MNIST images.
> Display CNN reconstructed: Shows the images reconstructed by the CNN autoencoder.
> Display RNN reconstructed: Shows the images reconstructed by the RNN autoencoder.
7. Show(): This command displays the plots.

This architecture involves training autoencoders with both CNN and RNN (LSTM) components, which is a common deep learning approach for image reconstruction and anomaly detection tasks.

Deep neural networks (DNNs) are a class of machine learning models composed of multiple layers of interconnected nodes (neurons) that learn to transform input data into output predictions. Different architectures of DNNs are designed to handle various types of data and tasks. Here are three common types of DNN architectures: Recurrent Neural Networks (RNNs), Convolutional Neural Networks (CNNs), and Long Short-Term Memory networks (LSTMs).

## Convolutional neural networks (CNNs)
Purpose: CNNs are specialized for processing grid-like data, such as images.

**Key Components**
* Convolutional Layers: Apply convolutional filters to detect features like edges, textures, and patterns in the input image. These filters slide over the image, producing feature maps.
* Pooling Layers: Reduce the spatial dimensions of the feature maps, retaining important information while reducing computational complexity. Max pooling is a common pooling technique.
* Fully Connected Layers: Neurons in these layers are fully connected to all activations in the previous layer, and they often serve as the final layers in a CNN, where classification or regression is performed.

**Application**
* Image classification (e.g., identifying objects in images)
* Object detection (e.g., detecting and localizing objects within an image)
* Image segmentation (e.g., dividing an image into regions with different objects)
* Video analysis and image generation (e.g., GANs)

![image](https://github.com/user-attachments/assets/74a4e1f6-08fb-42b4-8b69-f00484803099)

![image](https://github.com/user-attachments/assets/a0524fa3-ba6c-4eba-b518-c480730dfe17)

The Convolutional layer applies filters to the input image to extract features, the Pooling layer down samples the image to reduce computation, and the fully connected/dense layer makes the final prediction. The network learns the optimal filters through backpropagation and gradient descent.

## Recurrent neural networks (RNNs)
Purpose: RNNs are designed for sequential data, where the order of inputs matters, such as time series, text, or speech.

**Key Components**
* Recurrent Layers: In an RNN, the output from the previous time step is fed back into the network along with the new input. This allows the network to maintain a memory of previous inputs, making it suitable for tasks involving sequences.
* Hidden States: The hidden state in an RNN captures information about previous inputs in the sequence. It gets updated at each time step, influencing the output.

**Applications**
* Natural language processing (NLP) tasks like text generation, sentiment analysis, and machine translation
* Time series forecasting (e.g., predicting stock prices or weather patterns)
* Speech recognition and generation
* Sequential data classification (e.g., activity recognition in sensor data)

![image](https://github.com/user-attachments/assets/61b71d55-e69e-4f87-970b-f061ad1c80d1)

![image](https://github.com/user-attachments/assets/4ab959f4-036a-4f62-8eda-d4463c20ae11)

## Long short-term memory networks (LSTMs)
Purpose: LSTMs are a specialized type of RNN designed to better capture long-term dependencies in sequential data.

**Key Components**
Memory Cell: The core of an LSTM is the memory cell, which retains information over time. It is regulated by three gates:
* Input Gate: Controls how much of the new input to store in the memory cell.
* Forget Gate: Decides what information to discard from the memory cell.
* Output Gate: Determines the output of the LSTM at the current time step based on the memory cell's state.
Gating Mechanism: The gates use sigmoid functions to control the flow of information, ensuring that relevant information is retained and irrelevant information is discarded.

**Applications**
* Long-term sequence prediction (e.g., language modeling, text generation)
* Machine translation (e.g., translating sentences from one language to another)
* Speech synthesis and recognition
* Video analysis and anomaly detection in sequential data

![image](https://github.com/user-attachments/assets/16008a05-b77d-451b-a7b6-242d0ff7b2fa)

* CNNs: Best suited for spatial data like images and videos, focusing on local feature detection through convolution.
* RNNs: Ideal for sequential data where the order of inputs is crucial. RNNs are suitable for tasks where previous context influences the current output, such as in text or time series.
* LSTMs: A type of RNN that excels at capturing long-term dependencies in sequences, making it particularly effective for tasks like language modeling and speech recognition.

Each of these architectures has unique strengths and is applied in different contexts, depending on the nature of the data and the task at hand.

![image](https://github.com/user-attachments/assets/e6e98b12-4021-4fe2-809c-00a2c836cd8d)



















































































































































































