This page explains how **Principal Component Analysis (PCA)** was implemented from scratch on the **Auto MPG dataset** and why each step is important.

---

## **Step 1: Covariance Matrix**

PCA finds directions (principal components) that capture the most variance in the data.

* The **covariance matrix** shows how each feature varies with every other feature.
* Large absolute values indicate strong correlation, which PCA will try to capture.

```python
n = X_scaled.shape[0]
cov_matrix = (X_scaled.T @ X_scaled) / (n - 1)
print(cov_matrix)
```

---

## **Step 2: Eigen Decomposition**

* Eigenvalues → amount of variance explained by each principal component
* Eigenvectors → direction of each principal component in the feature space

```python
eigenvalues, eigenvectors = np.linalg.eig(cov_matrix)
print("Eigenvalues:", eigenvalues)
print("Eigenvectors (first row):", eigenvectors[0])
```

Sorting eigenvalues in descending order identifies the components that explain the most variance.

---

## **Step 3: Pure Python Implementation (Optional)**

To understand PCA fully, we can implement **Jacobi’s algorithm** using only Python:

```python
py_eigenvalues, py_eigenvectors = jacobi_eigenvalue_algorithm(cov_matrix.tolist())
```

* This computes eigenvalues and eigenvectors **without relying on NumPy**.
* Sorted results match NumPy’s output, validating our implementation.

---

## **Step 4: Sort Components**

* Components are sorted by **explained variance**, so the first component explains the most variance, the second the next most, and so on.

```python
idx = np.argsort(eigenvalues)[::-1]
sorted_eigenvalues = eigenvalues[idx]
sorted_eigenvectors = eigenvectors[:, idx]
```

* This makes it easy to **reduce dimensionality** while keeping the most important information.

---

## **Step 5: Explained Variance**

* Shows how much variance each principal component captures:

```python
explained_variance_ratio = sorted_eigenvalues / np.sum(sorted_eigenvalues)
cumulative_variance = np.cumsum(explained_variance_ratio)
print("Explained Variance Ratio:", explained_variance_ratio)
print("Cumulative Explained Variance:", cumulative_variance)
```

Example (first 4 components):

* PC1 → 0.672 (cumulative 0.672)
* PC2 → 0.118 (cumulative 0.790)
* PC3 → 0.101 (cumulative 0.891)
* PC4 → 0.061 (cumulative 0.952)

- First 2–3 components capture most of the variance → can reduce from 8 dimensions to 2–3.

---

## **Important Stuff**

* PCA transforms correlated features into **uncorrelated principal components**.
* Eigenvectors define the new axes; eigenvalues show which axes are most important.
* Standardization is very important to make sure features with larger scales don’t dominate.
* This manual approach shows what happens **behind the scenes** before using scikit-learn.

