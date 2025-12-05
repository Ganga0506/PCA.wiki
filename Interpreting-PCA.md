# Interpreting PCA 

This page explains *why* the results make sense for the **Auto MPG dataset**, and interprets what each principal component (PC) represents.

---

# Step 1: Covariance Matrix

### Strong correlations are observed in the dataset:


| Variables                             | Correlation          |
| ------------------------------------- | ------------------ |
| mpg vs weight/displacement/horsepower | ≈ –0.80 to –0.83  |
| displacement vs horsepower            | 0.90+              |
| cylinders vs displacement             | 0.95               |
| weight vs displacement                | 0.93+              |

### Why this makes sense

The Auto MPG dataset reflects **1970s–1980s car engineering**:

* Bigger engines → more horsepower  
* Bigger engines → higher displacement  
* Higher displacement → heavier cars  
* Heavier, more powerful cars → lower fuel efficiency (mpg)

This results in **clusters of variables**, making PCA effective.

Many features measure the same underlying concept — **car size and power**. PCA compresses this into **one dimension**, which is why **PC1 explains ~67% of the variance**.

---

# Step 2: Eigenvalues

Eigenvalues:
[5.3896, 0.9461, 0.8137, 0.4874, 0.1833, 0.1146, 0.0537, 0.0320]


### Why the Numbers Make Sense

* Total variance = number of features = **8**  
* PC1 explains **5.39/8 ≈ 67%**  
* PC2 explains **~11.8%**  
* PC3 explains **~10%**  
* Remaining PCs explain very little  

This shows variables in the dataset are highly related.

---

# Step 3: Explained Variance

Explained variance ratios:

PC1: 67.2%
PC2: 11.8%
PC3: 10.1%
PC4: 6.1%
PC5–PC8: each < 3%


### Interpretation

* **PC1 “does the heavy lifting”** — capturing weight, cylinders, displacement, horsepower, mpg → essentially **vehicle size + engine power**.  
* **PC2 & PC3** capture smaller themes like acceleration, model year, or origin.

---

# Step 4: Principal Component Interpretations

Based on eigenvectors and loadings:

## PC1 — “Car Size / Power vs Fuel Efficiency” (67%)

This has:

* Positive → cylinders, displacement, horsepower, weight  
* Negative → mpg  

**Meaning:**  

* Distinguishes big, powerful cars (high cylinders, big engines, heavy, low mpg)  
  vs  
* Small, fuel-efficient cars(light, high mpg)  

* **In this dataset, cars with big engines tend to be heavier and less fuel-efficient. These variables all “move together” (high correlations), so PCA naturally combines them.**

PC1 represents the main dimension of variation — **big cars vs compact cars**.

---

## PC2 — “Acceleration + Model Year Trend” (~12%)

Dominant variables:

* model year, acceleration

**Meaning:**  

* Captures shifts in car design:  
  * Newer cars → lighter, more efficient, faster  
  * Older cars → heavier, slower, bigger engines  

* **After accounting for “engine size” in PC1, the next largest variation in the data comes from technological differences.**
* In other words, PC2 captures the variation due to model year trends + acceleration characteristics.**

PC2 shows the **industry transition over time**.

---

## PC3 — “Design Differences” (~10%)

This has:

* Features, acceleration

**Meaning:**  

* Separates **American cars** (bigger, heavier) vs **European cars** (smaller, efficient)  
* Shows the **regional design styles**, not engine size.


---

## PCs 4–8 — “Minor Dimensions” (<6% each)

Capture:

* Small differences in acceleration and weight/horsepower 
* Noise/randomness  

No strong meaning




