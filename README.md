# 🧠 Hands-on Introduction to Neural Networks

A hands-on deep learning project that introduces **Neural Networks** using the **MNIST handwritten digit dataset**.

## 📌 Project Overview

This project demonstrates the basic workflow of building and working with a neural network for handwritten digit classification.

The **MNIST dataset** contains 70,000 handwritten digit images representing digits from **0 to 9**. Each image has a size of **28 × 28 pixels**, with pixel values ranging from 0 to 255.

## 🎯 Objectives

* Understand the basics of Neural Networks
* Load and explore the MNIST dataset
* Analyze image dimensions and dataset shapes
* Visualize handwritten digit images
* Prepare data for a neural network
* Build a neural network using TensorFlow/Keras
* Train and evaluate the model
* Understand the model's predictions

## 📊 Dataset

**Dataset:** MNIST Handwritten Digits

| Property        | Details        |
| --------------- | -------------- |
| Total Images    | 70,000         |
| Training Images | 60,000         |
| Testing Images  | 10,000         |
| Image Size      | 28 × 28 pixels |
| Classes         | 10             |
| Classes         | Digits 0–9     |
| Pixel Range     | 0–255          |

The notebook loads the dataset using `keras.datasets.mnist.load_data()`.

## 🛠️ Technologies & Libraries

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

The notebook specifically imports TensorFlow/Keras for neural-network development, Scikit-learn for dataset splitting, and Matplotlib/Seaborn for visualization.

## 🔄 Project Workflow

```text
MNIST Dataset
      ↓
Data Loading
      ↓
Data Exploration
      ↓
Image Visualization
      ↓
Data Preprocessing
      ↓
Neural Network Creation
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Digit Prediction
```

## 📁 Project Structure

```text
Hands-on-Introduction-to-Neural-Networks/
│
├── Hands_on_Introduction_to_Neural_Networks_Notebook.ipynb
└── README.md
```

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone <your-github-repository-link>
```

### 2. Open the notebook

Open:

```text
Hands_on_Introduction_to_Neural_Networks_Notebook.ipynb
```

You can run it using **Google Colab** or **Jupyter Notebook**.

### 3. Install the required libraries

The notebook specifies TensorFlow 2.18.0 along with versions of Scikit-learn, Matplotlib, Seaborn, NumPy, and Pandas.

## 💡 Key Learning

Through this project, I gained hands-on experience with:

* Neural Network fundamentals
* Image classification
* MNIST dataset handling
* TensorFlow and Keras
* Data visualization
* Model training and evaluation
* Working with deep learning datasets
