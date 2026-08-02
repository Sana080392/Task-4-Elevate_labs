# Logistic Regression for Breast Cancer Classification

## Project Overview

This project implements **Logistic Regression**, a supervised machine learning algorithm used for **binary classification**, on the **Breast Cancer Wisconsin (Diagnostic) Dataset**. The objective is to classify breast tumors as **Malignant (M)** or **Benign (B)** based on features extracted from digitized images of fine needle aspirates (FNA).

The project demonstrates the complete machine learning workflow, including data preprocessing, feature standardization, model training, evaluation using multiple performance metrics, threshold tuning, and visualization of the sigmoid function.

---

## Dataset

- **Dataset Name:** Breast Cancer Wisconsin (Diagnostic)
- **File Name:** `data.csv`

### Target Variable

| Label | Meaning |
|--------|---------|
| M | Malignant (Cancerous) |
| B | Benign (Non-Cancerous) |

### Dataset Features

The dataset contains **30 numerical features** describing characteristics of breast cell nuclei, including:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave Points
- Symmetry
- Fractal Dimension

Each feature includes mean, standard error, and worst values.

---

## Objectives

- Load and preprocess the dataset.
- Split the dataset into training and testing sets.
- Standardize numerical features.
- Train a Logistic Regression model.
- Evaluate the model using:
  - Confusion Matrix
  - Precision
  - Recall
  - ROC Curve
  - ROC-AUC Score
- Tune the classification threshold.
- Explain the sigmoid function used in Logistic Regression.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

### Step 1: Import Libraries

Import all required Python libraries for data analysis, visualization, preprocessing, and machine learning.

### Step 2: Load Dataset

Read the `data.csv` file using Pandas.

### Step 3: Data Preprocessing

- Remove unnecessary columns (`id` and `Unnamed: 32`).
- Convert the target variable:
  - M → 1
  - B → 0
- Separate input features and target variable.

### Step 4: Train-Test Split

Split the dataset into:

- 80% Training Data
- 20% Testing Data

using `train_test_split()`.

### Step 5: Feature Standardization

Normalize feature values using `StandardScaler` to improve model performance.

### Step 6: Train Logistic Regression Model

Train the Logistic Regression classifier using the standardized training data.

### Step 7: Model Evaluation

Evaluate the trained model using:

- Confusion Matrix
- Precision
- Recall
- Classification Report
- ROC Curve
- ROC-AUC Score

### Step 8: Threshold Tuning

Test different probability thresholds (0.3, 0.4, 0.5, 0.6, 0.7) and observe changes in precision and recall.

### Step 9: Sigmoid Function

Plot the sigmoid function to understand how Logistic Regression converts linear outputs into probabilities.

---

## Evaluation Metrics

### Confusion Matrix

The confusion matrix summarizes the model's predictions by showing:

- True Positives (TP)
- True Negatives (TN)
- False Positives (FP)
- False Negatives (FN)

### Precision

Precision measures the proportion of correctly predicted positive cases among all predicted positive cases.

**Formula:**

Precision = TP / (TP + FP)

### Recall

Recall measures the proportion of actual positive cases correctly identified by the model.

**Formula:**

Recall = TP / (TP + FN)

### ROC Curve

The Receiver Operating Characteristic (ROC) Curve plots the True Positive Rate against the False Positive Rate for different classification thresholds.

### ROC-AUC Score

The Area Under the ROC Curve (AUC) measures the classifier's ability to distinguish between malignant and benign tumors.

- AUC = 1.0 → Perfect classifier
- AUC = 0.5 → Random classifier

Higher AUC values indicate better model performance.

---

## Threshold Tuning

By default, Logistic Regression classifies observations using a probability threshold of **0.5**.

Changing the threshold affects prediction performance:

| Threshold | Effect |
|-----------|--------|
| Lower Threshold | Higher Recall, Lower Precision |
| Higher Threshold | Higher Precision, Lower Recall |

Threshold tuning helps optimize the model based on the application's requirements.

---

## Sigmoid Function

The sigmoid function converts the linear output of Logistic Regression into a probability value between 0 and 1.

**Formula:**

σ(z) = 1 / (1 + e⁻ᶻ)

where **z** is the weighted sum of input features.

### Properties

- Output ranges between 0 and 1.
- Produces probability estimates.
- Supports binary classification.
- Values greater than the chosen threshold are classified as positive.

---

## Expected Results

The Breast Cancer Wisconsin dataset typically produces excellent performance with Logistic Regression.

Expected performance:

- Accuracy: 95–99%
- High Precision
- High Recall
- ROC-AUC close to 1.0

Actual values may vary depending on the train-test split and random state.

---

## Project Structure

```
Breast-Cancer-Logistic-Regression/
│
├── data.csv
├── logistic_regression.py
├── README.md
└── requirements.txt
```

---

## Conclusion

This project demonstrates the successful implementation of Logistic Regression for binary classification of breast tumors. The workflow includes data preprocessing, feature scaling, model training, evaluation using confusion matrix, precision, recall, ROC-AUC, threshold tuning, and visualization of the sigmoid function. The results show that Logistic Regression is an effective and reliable algorithm for breast cancer diagnosis, achieving high predictive performance on the Breast Cancer Wisconsin dataset.
