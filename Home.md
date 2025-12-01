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

## **Quick Links**

Use these pages to navigate through the key topics:

## 📁 Quick Links

- [[Dataset Details|Dataset Details]]
- [[Cleaning & Preprocessing|Cleaning & Preprocessing]]
- [[PCA From Scratch|PCA From Scratch]]
- [[Scikit-Learn PCA|Scikit-Learn PCA]]
- [[Results & Comparison|Results & Comparison]]
- [[Visualizations|Visualizations]]


---

## **Purpose of the Project**

The main goal of this project is to **understand PCA at a deeper level** by connecting it directly to linear algebra:

* How the covariance matrix is formed
* How eigenvalues and eigenvectors determine directions of maximum variance
* Why principal components are orthogonal
* What PCA is actually doing “behind the scenes” before sklearn simplifies everything

By implementing PCA manually first, this project builds strong intuition about how PCA works mathematically.
