This page explains how **Principal Component Analysis (PCA)** was performed using **scikit-learn** on the **Auto MPG dataset**, and compares it with the manual implementation.

---

## **Step 1: Load and Clean Data**

* Cleaning steps are **identical** to the scratch implementation:

  * Remove rows where `horsepower = '?'`
  * Convert `horsepower` to numeric
  * Drop the `name` column (too many unique values, not numeric)

```python
import pandas as pd
Auto = pd.read_csv('Auto.csv')

# Remove rows with missing horsepower
Auto = Auto[Auto['horsepower'] != '?']

# Convert horsepower to numeric
Auto['horsepower'] = pd.to_numeric(Auto['horsepower'])

# Drop 'name' column
if 'name' in Auto.columns:
    Auto = Auto.drop(columns=['name'])

print("Cleaned Data Shape:", Auto.shape)
print(Auto.head())
```

* **Result:** 392 rows × 8 numeric features, ready for PCA.

---

## **Step 2: Standardize Data**

* PCA is sensitive to feature scales, so we use **StandardScaler** to mean-center and scale each feature.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(Auto)

print("Mean of scaled data:\n", X_scaled.mean(axis=0))
print("Std of scaled data:\n", X_scaled.std(axis=0))
```

* **Mean ≈ 0, Std ≈ 1** for all features

---

## **Step 3: Perform PCA**

* Use scikit-learn’s **PCA** class to compute principal components.

```python
from sklearn.decomposition import PCA

pca = PCA()
pca.fit(X_scaled)
```

* `pca.explained_variance_` → eigenvalues (amount of variance per component)
* `pca.components_` → eigenvectors (principal component directions)
* `pca.explained_variance_ratio_` → fraction of total variance explained

---

## **Step 4: Results**

* **Eigenvalues (Explained Variance):**

```python
print(pca.explained_variance_)
```

* **Eigenvectors (Components):**

```python
print(pca.components_)
```

* **Explained Variance Ratio:**

```python
print(pca.explained_variance_ratio_)
```

Example (first 4 components):

* PC1 → 0.672 (cumulative 0.672)
* PC2 → 0.118 (cumulative 0.790)
* PC3 → 0.101 (cumulative 0.891)
* PC4 → 0.061 (cumulative 0.952)

- Matches closely with the manual PCA implementation.

---

## **Important Stuff**

* scikit-learn PCA **automates all steps**: covariance calculation, eigen decomposition, and sorting.
* Results are consistent with **manual PCA**.
* Gives the **explained variance ratio** directly, making it easy to decide how many components to keep.
* Standardization beforehand is still pretty important.

---

