# Bank-Marketing-Prediction-ANN
Binary classification using Artificial Neural Networks (ANN) with TensorFlow and Keras.


# Bank Marketing Prediction using ANN

## Overview
A binary classification project using an Artificial Neural Network (ANN) to predict whether a customer will subscribe to a bank term deposit.

## Dataset
- **Source:** [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Target:** `y` (Yes/No)

## Technologies
Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | TensorFlow | Keras

## Preprocessing
- Removed duplicate records.
- Applied OneHotEncoder to categorical features.
- Scaled numerical features using StandardScaler.
- Handled class imbalance using class weights.
- Used training, validation and test splits.

## ANN Architecture
- Dense layer: 64 neurons, ReLU
- Dropout
- Dense layer: 32 neurons, ReLU
- Dropout
- Output layer: 1 neuron, Sigmoid

**Optimizer:** Adam  
**Loss:** Binary Crossentropy  
**Callback:** EarlyStopping

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 88.76% |
| Precision | 50.06% |
| Recall | 83.62% |
| F1-score | 62.63% |

## Evaluation Visualizations
- Accuracy and loss curves
- Confusion matrix
- ROC curve
- Precision-Recall curve

## Key Learnings
- ANN implementation using TensorFlow/Keras.
- Feature preprocessing and class imbalance handling.
- Model evaluation and threshold tuning.

## Status
Completed – Educational deep learning project.
