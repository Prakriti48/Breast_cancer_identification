# 🩺 Breast Cancer Classification using Machine Learning

This project predicts whether a breast tumor is **malignant** (cancerous) or **benign** (non-cancerous) using a Logistic Regression model trained on the Scikit-learn Breast Cancer Wisconsin dataset.

---

## 📂 Project Files

*   **`PROJECT_1_Breast_cancer_classification_using_ML.ipynb`** – A Google Colab / Jupyter Notebook with the complete code for loading the dataset, preprocessing, training, and evaluation.

---

## 📊 Dataset Overview

*   **Source:** Scikit-learn’s Breast Cancer Wisconsin dataset.
*   **Samples:** 569
*   **Features:** 30 numerical features describing cell nuclei in breast tissue (e.g., radius, texture, smoothness).
*   **Target Variable:**
    *   `0` → **Malignant** (cancerous)
    *   `1` → **Benign** (non-cancerous)

---

## 🚀 Features of the Project

*   Loads the dataset directly from the **`scikit-learn`** library.
*   Splits data into training and testing sets for reliable evaluation.
*   Trains a **Logistic Regression** classifier.
*   Evaluates the model's performance using an **accuracy score**.

---

## 🛠 Tech Stack

*   **Python 3**
*   **NumPy** & **Pandas** – For data handling and manipulation.
*   **Scikit-learn** – For the dataset, model, and evaluation metrics.
*   **Google Colab / Jupyter Notebook** – As the execution environment.

---

## 📈 Workflow

1.  **Import Dependencies** – Load `numpy`, `pandas`, and `sklearn`.
2.  **Load Dataset** – Fetch the Breast Cancer dataset directly from Scikit-learn.
3.  **Explore Dataset** – Check feature names, target labels, and the shape of the data.
4.  **Split Data** – Divide the data into training and testing sets.
5.  **Train Model** – Train a **Logistic Regression** model on the training data.
6.  **Evaluate Model** – Calculate the **accuracy score** on the test data to measure performance.

---

## ▶ How to Run in Google Colab

1.  Upload the **`PROJECT_1_Breast_cancer_classification_using_ML.ipynb`** notebook to Google Colab.
2.  Run all cells in sequence by selecting **Runtime > Run all**.
3.  No dataset upload is needed, as it loads automatically from Scikit-learn.

---

## 📌 Future Enhancements

*   Test additional classifiers like **Random Forest**, **SVM**, and **KNN**.
*   Apply **feature scaling** (e.g., `StandardScaler`) to potentially improve model performance.
*   Perform **hyperparameter tuning** to optimize the chosen models.
*   Build a simple web application for real-time predictions.
