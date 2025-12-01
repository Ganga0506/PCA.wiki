This page compares the **PCA results** from **manual implementation** and **scikit-learn** on the **Auto MPG dataset**.

---

## **Step 1: Eigenvalues Comparison**

* Both methods produce **identical eigenvalues**, showing the scratch implementation is correct.

```python
import pandas as pd
import numpy as np

comparison_df = pd.DataFrame({
    'Component': range(1, len(scratch_eigenvalues) + 1),
    'Scratch Eigenvalues': scratch_eigenvalues,
    'Sklearn Eigenvalues': sklearn_eigenvalues,
    'Diff Eigenvalues': np.abs(scratch_eigenvalues - sklearn_eigenvalues),
    'Scratch Var Ratio': scratch_explained_variance_ratio,
    'Sklearn Var Ratio': sklearn_explained_variance_ratio
})

print(comparison_df.round(6))
```

* **Observation:**

  * All differences are **0** → both methods give the same principal components.
  * Explained variance ratios are also identical, showing that variance captured per component is the same.

---

## **Step 2: Scree Plot Comparison**

* A **visual comparison** of explained variance ratio per component also verifies that both methods align.

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))

# Scratch PCA
plt.plot(range(1, len(scratch_explained_variance_ratio) + 1), 
         scratch_explained_variance_ratio, 
         'o-', label='From Scratch', linewidth=4, alpha=0.5)

# Scikit-Learn PCA
plt.plot(range(1, len(sklearn_explained_variance_ratio) + 1), 
         sklearn_explained_variance_ratio, 
         'x--', label='Scikit-Learn', color='red')

plt.xlabel('Principal Component')
plt.ylabel('Explained Variance Ratio')
plt.title('Scree Plot Comparison: Scratch vs Scikit-Learn')
plt.legend()
plt.grid(True)
plt.show()
```

* **Observation:**

  * Lines overlap perfectly → both methods identify the **same variance distribution**.
  * First 2–3 components capture most of the variance → dimensionality reduction is justified.

---

## **Step 3: Important Stuff**

* Manual and scikit-learn PCA **produce identical results** for eigenvalues, eigenvectors, and explained variance ratios.
* Confirms that scratch PCA implementation is mathematically correct.
* Scree plot shows how much variance each component explains and helps decide how many components to keep.
