# **PCA Analysis on Auto MPG Dataset**

Welcome to the project wiki! This project performs **Principal Component Analysis (PCA)** on the **Auto MPG dataset** to explore dimensionality reduction, interpret feature relationships, and compare a manual PCA implementation with scikit-learn’s built-in PCA.

---

## **Project Overview**

The dataset contains various characteristics of cars manufactured between 1970–1982, such as horsepower, weight, displacement, acceleration, year, and more.

This project:

* Cleans and preprocesses the dataset
* Implements **PCA from scratch** (using covariance matrix + eigen decomposition)
* Uses **scikit-learn’s PCA** for comparison
* Evaluates and visualizes the results
* Compares differences in outputs between both PCA methods

---

## 📁 **Quick Links**

Use these pages to navigate through the key topics:

* **[[Dataset Details](https://chatgpt.com/g/g-p-68d160e8db308191b62f566ff0ccd548-2600-honors-project/c/dataset-details)](dataset-details)**
* **[[Cleaning & Preprocessing](https://chatgpt.com/g/g-p-68d160e8db308191b62f566ff0ccd548-2600-honors-project/c/cleaning-and-preprocessing)](cleaning-and-preprocessing)**
* **[[PCA From Scratch](https://chatgpt.com/g/g-p-68d160e8db308191b62f566ff0ccd548-2600-honors-project/c/pca-from-scratch)](pca-from-scratch)**
* **[[Scikit-Learn PCA](https://chatgpt.com/g/g-p-68d160e8db308191b62f566ff0ccd548-2600-honors-project/c/sklearn-pca)](sklearn-pca)**
* **[[Results & Comparison](https://chatgpt.com/g/g-p-68d160e8db308191b62f566ff0ccd548-2600-honors-project/c/results-comparison)](results-comparison)**
* **[[Visualizations](https://chatgpt.com/g/g-p-68d160e8db308191b62f566ff0ccd548-2600-honors-project/c/visualizations)](visualizations)**

---

## **Dataset Summary**

* **Original Columns:**
  `mpg`, `cylinders`, `displacement`, `horsepower`, `weight`, `acceleration`, `year`, `origin`, `name`
* **Problematic Values:**
  Rows with `horsepower = '?'` removed.
* **Column Dropped:**
  `name` (categorical with many unique values)
* **Final Shape After Cleaning:**
  **392 rows × 8 numerical features**

Before applying PCA, the features are standardized using **StandardScaler** so each variable contributes equally.


## 🧮 **Purpose of the Project**

The main goal of this project is to **understand PCA at a deeper level** by connecting it directly to linear algebra:

* How the covariance matrix is formed
* How eigenvalues and eigenvectors determine directions of maximum variance
* Why principal components are orthogonal
* What PCA is actually doing “behind the scenes” before sklearn simplifies everything

By implementing PCA manually first, this project builds strong intuition about how PCA works mathematically.
