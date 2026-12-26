#  Ford Car Price Prediction — EDA

Exploratory Data Analysis (EDA) on the Ford used car dataset (`ford.csv`) using Python, pandas, NumPy, Matplotlib, and Seaborn. This notebook inspects dataset structure, verifies data quality, and visualizes how key factors like year, mileage, and correlations relate to car prices.

---

##  Dataset Overview
- **File:** `ford.csv`
- **Size:** 17,966 rows × 9 columns
- **Missing Values:** 0 null values across all columns
- **Features:**
  - `model` — Ford car model
  - `year` — Registration year
  - `price` — Selling price (target variable)
  - `transmission` — Manual, Automatic, or Semi-Auto
  - `mileage` — Total distance driven
  - `fuelType` — Petrol, Diesel, Hybrid, Electric, etc.
  - `tax` — Annual road tax
  - `mpg` — Miles per gallon (fuel efficiency)
  - `engineSize` — Engine capacity in litres

---

##  What This Notebook Does
1. **Environment Setup & Data Loading** — Imports required libraries and loads `ford.csv` into a pandas DataFrame.
2. **Initial Inspection** — Checks dataset shape, column data types (`info()`), and summary statistics (`describe()`).
3. **Missing-Value Audit** — Confirms zero null values across the dataset.
4. **Visual Exploratory Data Analysis:**
   - **Price Distribution:** Histogram with KDE curve to inspect skewness and price range.
   - **Correlation Heatmap:** Matrix and annotated heatmap showing linear relationships between numerical features.
   - **Year vs. Price:** Boxplot comparing how car prices shift across registration years.
   - **Mileage vs. Price:** Scatter plot illustrating how price generally decreases as mileage increases.

---

##  Data Quality Notes (Before Modeling)
Summary statistics reveal a few anomalies worth cleaning before training a regression model:
- `year` contains an outlier value reaching `2060`.
- `engineSize` has entries starting at `0.0`.
- `mpg` reaches up to `201.8`.

---

##  Tech Stack
- **Python 3**
- **pandas** & **NumPy** — Data manipulation and numerical analysis
- **Matplotlib** & **Seaborn** — Data visualization

---

##  How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/jadonhemant9368-dot/Car_price_prediction.git](https://github.com/jadonhemant9368-dot/Car_price_prediction.git)
