This page describes how the **Auto MPG dataset** was cleaned and prepared for PCA.

---

## Steps

1. **Load Data**

   * Original dataset: 397 rows, 9 columns (`mpg, cylinders, displacement, horsepower, weight, acceleration, year, origin, name`).

2. **Clean Data**

   * Remove rows where `horsepower = '?'` → 392 rows remain.
   * Convert `horsepower` to numeric.
   * Drop `name` column (too many unique values, not needed for PCA).

3. **Standardize Data**

   * Mean-center each feature (mean = 0).
   * Scale each feature by its standard deviation (std = 1).
   * Ensures all features contribute equally to PCA.

---

## Result

* **Final shape:** 392 rows × 8 numerical features
* Dataset is now **clean, numeric, and standardized** — ready for PCA.
