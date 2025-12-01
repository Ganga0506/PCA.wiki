# Dataset Details

This project uses the **Auto MPG dataset** (1970–1982) with 392 cleaned rows and 8 numeric features.

---

## Dataset Summary

* **Original Columns:** mpg, cylinders, displacement, horsepower, weight, acceleration, year, origin, name
* **Problematic Values:** Rows with `horsepower = '?'` removed
* **Column Dropped:** `name`
* **Final Shape:** 392 rows × 8 numerical features

---

## Why the `name` Column Was Removed

* It is a text field with many unique values.
* PCA only works on numeric features.
* The name of the car does not contribute to understanding variance.

---

## Features

* **mpg:** fuel efficiency
* **cylinders:** number of engine cylinders
* **displacement:** engine size
* **horsepower:** engine power
* **weight:** car weight
* **acceleration:** 0–60 mph time
* **year:** model year
* **origin:** car origin (1 = USA, 2 = Europe, 3 = Asia)

---

## Rows

* **Raw dataset:** 397 rows
* **After cleaning:** 392 rows
