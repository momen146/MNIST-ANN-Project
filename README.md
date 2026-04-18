MNIST Handwritten Digit Classification using ANN 🧠
📌 Project Overview
This project builds a simple Artificial Neural Network (ANN) to classify handwritten digits (0-9) using the famous MNIST dataset. It demonstrates the foundational steps of deep learning, including data preprocessing, model building, training, and evaluation.

🛠️ Tools & Technologies Used
Python: The core programming language.
TensorFlow / Keras: For building and training the neural network.
NumPy & Pandas: For data manipulation and array operations.
Matplotlib / Seaborn: For visualizing the data and model performance.
Google Colab: As the primary development environment.
📊 About the Dataset
The MNIST database is a large database of handwritten digits commonly used for training image processing systems.

Training set: 60,000 images
Testing set: 10,000 images
Format: 28x28 pixels, grayscale images.
⚙️ Project Workflow
Data Loading: Importing the dataset directly via keras.datasets.
Data Preprocessing: Flattening the 2D images and normalizing pixel values (scaling from 0-255 to 0-1) to help the model learn faster and more accurately.
Model Architecture: - Building a Sequential model in Keras.
Using Dense layers with ReLU activation functions for hidden layers.
Using a Softmax activation function in the output layer to classify the 10 possible digits.
Compilation & Training: Compiling the model using the Adam optimizer and Sparse Categorical Crossentropy loss function, followed by training the model on the data.
Evaluation: Testing the model against unseen data to determine its final accuracy.
🚀 How to View / Run This Project
You can view the code directly here on GitHub by clicking on the NN_Simple_project.ipynb file.
To run the code yourself:
Download the .ipynb file.
Upload it to Google Colab or open it locally using Jupyter Notebook.
Run all the cells sequentially.
📈 Conclusion
This simple ANN demonstrates high efficiency in basic image classification tasks, providing a solid foundation for more complex computer vision models.

