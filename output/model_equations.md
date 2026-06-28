# Categorical Feature Engineering & Encoding Report

## 1. Variable Transformations and Exclusions

To prepare the dataset for linear regression, categorical features must be converted into numerical representations, while uninformative or redundant features must be handled appropriately.

* **Variables Requiring Dummy Encoding:**
    * **`region`** (4 levels: East, North, South, West): Converted to dummy variables to capture regional variations.
    * **`store_type`** (4 levels: Airport, High Street, Mall, Residential): Converted to dummy variables to capture spatial/location-type variations.
* **Variables Requiring No Conversion:**
    * **`holiday_flag`**: Already numerically encoded as binary ($0/1$), making it directly usable in the regression model.
* **Excluded or Specially Transformed Variables:**
    * **`store_id`**: Excluded entirely. As a unique database identifier, it carries no predictive signal and would introduce high-cardinality noise.
    * **`month`**: Excluded from dummy encoding and instead converted into an **ordinal variable (1–4)**. Because the dataset only spans 4 distinct time points, creating dummy variables for each month would exhaust too many degrees of freedom, reducing the statistical power of the model.

---

## 2. Dummy Variable Generation

The standard statistical rule for dummy encoding is:
$$\text{Number of Dummies} = \text{Number of Categories} - 1$$

Following this rule, the encoding process generated **6 new columns** in total:
* **`region`** (4 categories) $\rightarrow$ **3 dummy columns**
* **`store_type`** (4 categories) $\rightarrow$ **3 dummy columns**

---

## 3. Reference Categories (Baseline Selection)

To avoid perfect collinearity, one category from each feature must be omitted to act as the baseline or reference group.

* **`region` Baseline:** `East` (Omitted)
* **`store_type` Baseline:** `Airport` (Omitted)

**Selection Logic:** These baselines were selected alphabetically, matching the default "drop-first" behavior in standard data science libraries (e.g., `pandas.get_dummies(drop_first=True)` or `OneHotEncoder(drop='first')`).

*Note on Model Architecture:* The reference categories are not "missing" or ignored by the model. Instead, their effects are inherently captured within the model's **intercept** ($\beta_0$). Every calculated coefficient for the remaining dummy variables represents a direct shift relative to these specific baselines.

---

## 4. Mitigation of the Dummy Variable Trap

Dropping one category per feature is mathematically mandatory.

If all 4 categories for `region` were included alongside the intercept, any single category could be perfectly predicted by subtracting the sum of the other three from 1 (i.e., $\text{East} = 1 - \text{North} - \text{South} - \text{West}$).

This mathematical redundancy causes **perfect multicollinearity** (the Dummy Variable Trap). In matrix algebra, this renders the design matrix non-invertible, meaning the ordinary least squares (OLS) algorithm cannot compute a unique solution, and the model breaks down entirely. Dropping the baseline category removes this redundancy with zero loss of information.

---

## 5. Interpreting the Regression Coefficients

When reviewing the final regression output, coefficients for encoded categorical variables must be interpreted as a contrast against their respective reference categories, assuming all other variables remain fixed.

* **`region_West = +£25,582`**
    * *Interpretation:* Holding all other independent variables constant, a store located in the **West** region generates an average of **£25,582 more** in monthly sales compared to a store located in the baseline **East** region.
* **`store_type_Residential = -£44,580`**
    * *Interpretation:* Holding all other independent variables constant, a **Residential** store generates an average of **£44,580 less** in monthly sales compared to a store located at an baseline **Airport** location.
