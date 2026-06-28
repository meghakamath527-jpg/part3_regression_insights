# Data Preparation and Variable Selection Report

## 1. Dependent Variable (Target)
* **`monthly_sales`**: This is the primary target variable for the regression model. It represents the total monthly revenue per store and is the main metric the analysis aims to explain and predict.
* *Assumption Note*: It is assumed that `monthly_sales` is the designated dependent variable. If the business brief requires optimizing for profitability instead, **`monthly_profit`** could serve as an alternative target. *Please confirm the target variable prior to initiating model building.*

---

## 2. Potential Independent Variables

| Variable | Type | Notes / Statistical Insights |
| :--- | :--- | :--- |
| **`marketing_spend`** | Numerical (Continuous) | Moderate positive correlation with sales ($r \approx 0.41$). |
| **`footfall`** | Numerical (Continuous) | Strongest individual predictor ($r \approx 0.86$). |
| **`avg_discount_pct`** | Numerical (Continuous) | Slight negative correlation with sales ($r \approx -0.09$). |
| **`staff_count`** | Numerical (Integer) | Strong positive correlation with sales ($r \approx 0.81$). |
| **`inventory_availability_pct`** | Numerical (Continuous) | Weak positive correlation with sales. |
| **`competitor_distance_km`** | Numerical (Continuous) | Weak negative correlation with sales. |
| **`customer_rating`** | Numerical (Continuous) | Nearly zero correlation with sales ($-0.03$). |
| **`region`** | Categorical (4 levels) | East, North, South, West. Requires dummy/one-hot encoding. |
| **`store_type`** | Categorical (4 levels) | Residential, High Street, Airport, Mall. Requires dummy/one-hot encoding. |
| **`holiday_flag`** | Binary (0/1) | Already encoded numerically; ready for modeling. |

---

## 3. Variable Classification

### Numerical Variables
* `marketing_spend`
* `footfall`
* `avg_discount_pct`
* `staff_count`
* `inventory_availability_pct`
* `competitor_distance_km`
* `customer_rating`
* `monthly_sales` (Target)
* `monthly_profit` (Alternative Target / Exclude to avoid leakage)

### Categorical Variables
* `region` (4 levels: East, North, South, West)
* `store_type` (4 levels: Residential, High Street, Airport, Mall)
* *Note: Both variables must undergo dummy or one-hot encoding before running the regression model.*

---

## 4. Data Cleaning & Transformation Requirements

### Missing Values
The following variables contain missing data and require remediation prior to modeling:
* **`competitor_distance_km`**: 6 missing values (~1.9% of dataset).
* **`customer_rating`**: 8 missing values (~2.5% of dataset).
* *Recommendation*: Given the small proportion of missing data, **median imputation** is recommended to preserve row count without distorting distributions. Alternatively, row removal can be evaluated.

### Outliers to Investigate
* **`marketing_spend`**: A significant spike of **₹172,415** was observed for store **`STR-1007`** in February. This is roughly **3× the median** spend.
* *Action*: Investigate whether this represents a data entry error or a genuine marketing campaign blitz before proceeding.

### Feature Transformations
* **`month` column**: Currently stored as a full datetime object. For standard regression, it cannot be used raw.
* *Action*: Convert into either a **categorical month indicator** (dummy variables for seasonality effects) or an **ordinal variable** (1–4), depending on whether time is modeled as a fixed effect or a linear trend.

---

## 5. Variables Excluded from Regression

| Variable | Reason for Exclusion |
| :--- | :--- |
| **`store_id`** | Unique identifier; contains no predictive signal and adds unnecessary high-cardinality noise. |
| **`month`** | Unusable as a raw date format; must be transformed into categorical/ordinal features before use. |
| **`monthly_profit`** | Functions as a primary outcome variable similar to `monthly_sales`. Including it as an independent variable while predicting sales would cause **data leakage**, artificially inflating model performance. |