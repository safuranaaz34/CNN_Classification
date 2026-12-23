# CNN Image Classification – Cat vs Dog

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN)** using TensorFlow and Keras to classify images into two categories: **Cats and Dogs**.

The model learns image features through multiple convolutional and pooling layers and uses a sigmoid activation function to predict whether an input image belongs to the cat or dog category.

Data augmentation techniques are applied to improve model generalization and reduce overfitting.

## 🚀 Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Random

## 📂 Dataset

The dataset is divided into training and testing sets.

| Dataset | Number of Images | Image Dimensions |
|---|---:|---|
| Training | 2,000 | 100 × 100 × 3 |
| Testing | 400 | 100 × 100 × 3 |

The dataset is loaded using CSV files:

- `input.csv` – Training image data
- `labels.csv` – Training labels
- `input_test.csv` – Testing image data
- `labels_test.csv` – Testing labels

All images are normalized by dividing pixel values by 255.

## 🧠 CNN Model Architecture

The model consists of the following layers:

1. **Convolutional Layer (32 filters):** Extracts basic image features.
2. **Max Pooling Layer:** Reduces spatial dimensions.
3. **Dropout (0.25):** Helps prevent overfitting.
4. **Convolutional Layer (64 filters):** Learns more complex image features.
5. **Max Pooling Layer**
6. **Dropout (0.25)**
7. **Convolutional Layer (128 filters):** Extracts deeper image features.
8. **Max Pooling Layer**
9. **Dropout (0.25)**
10. **Flatten Layer:** Converts feature maps into a one-dimensional vector.
11. **Dense Layer (128 neurons):** Performs classification.
12. **Dropout (0.5)**
13. **Output Layer (1 neuron):** Uses sigmoid activation for binary classification.

### Model Configuration

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Batch Size: 32
- Epochs: 30
- Activation Function: ReLU and Sigmoid

## 🔄 Data Augmentation

ImageDataGenerator is used to increase training data variation through:

- Rotation (20 degrees)
- Width shifting (20%)
- Height shifting (20%)
- Horizontal flipping
- Zooming (20%)

These transformations help the model learn different variations of cat and dog images.

## 📊 Model Performance

After training for 30 epochs, the model achieved the following results:

| Metric | Result |
|---|---:|
| Training Accuracy | 71.25% |
| Testing Accuracy | **77.50%** |
| Testing Loss | 0.4884 |

## 🔍 Prediction

The trained model accepts a 100 × 100 RGB image and predicts whether it belongs to the cat or dog category.

The prediction is determined using a sigmoid probability threshold of 0.5.

- Output below or equal to 0.5: Dog
- Output above 0.5: Cat

## 💾 Model Saving

The trained CNN model is saved using:

```python
model.save('model.h5')
```

This allows the trained model to be reused without training it again.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CNN_Classification.git
```

### 2. Navigate to the Project Folder

```bash
cd CNN_Classification
```

### 3. Install Required Libraries

```bash
pip install numpy matplotlib tensorflow
```

### 4. Run the Project

Open the Jupyter Notebook and execute the cells sequentially.

Ensure that all four CSV dataset files are available in the project directory.

## 🎯 Learning Outcomes

Through this project, I explored:

- Fundamentals of Convolutional Neural Networks.
- Image preprocessing and normalization.
- Data augmentation techniques.
- CNN architecture and deep learning layers.
- Model training and validation.
- Binary image classification.
- Model evaluation and prediction.
- Saving trained deep learning models.

## 🔮 Future Improvements

- Improve classification accuracy through hyperparameter tuning.
- Experiment with deeper CNN architectures.
- Apply transfer learning using pretrained models.
- Build a web interface using Flask for image uploads and predictions.


---

⭐ If you find this project useful, consider giving the repository a star!
