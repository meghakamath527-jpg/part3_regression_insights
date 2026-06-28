# Store Performance Regression Analysis
**Capstone Project — Regression Analysis**
**Dataset:** regression_workbook.xlsx | 80 stores | 4 months | 320 observations

---

## Business Problem Summary

Retail leadership wants to understand what drives monthly sales across their store portfolio. Stores vary significantly in size, location, type, and performance — and the business needs to know which factors actually matter so they can make better decisions about where to invest, how to staff, and how to improve underperforming stores.

The goal of this analysis was to use regression modelling to identify which variables are most strongly associated with monthly sales, and to build a model that can help explain and predict store performance.

---

## Dataset Description

The dataset contains monthly performance records for 80 stores across four months (January to April 2025). Each row represents one store in one month, giving a total of 320 observations.

The data was provided as a single sheet called `store_performance` inside `regression_workbook.xlsx`.

| Column | Description |
|---|---|
| store_id | Unique identifier for each store |
| month | Month of the observation (Jan–Apr 2025) |
| region | Region the store is located in (East, North, South, West) |
| store_type | Type of store (Airport, High Street, Mall, Residential) |
| marketing_spend | Amount spent on marketing that month |
| footfall | Number of visitors to the store that month |
| avg_discount_pct | Average proportion of sales made at a discount |
| staff_count | Number of staff working that month |
| inventory_availability_pct | Percentage of stock available (not out of stock) |
| competitor_distance_km | Distance to nearest competitor in kilometres |
| holiday_flag | 1 if the month contains a public holiday, 0 if not |
| customer_rating | Average customer satisfaction rating (1–5 scale) |
| monthly_sales | Total sales for that month — this is the dependent variable |
| monthly_profit | Total profit for that month — excluded from modelling |

**Missing values identified:**
- `competitor_distance_km` — 6 missing values (flagged in cleaned data sheet)
- `customer_rating` — 8 missing values (flagged in cleaned data sheet)

Both were median-imputed for use in regression only. The original missing values are preserved and flagged in the cleaned data sheet.

---

## Dependent and Independent Variables

**Dependent Variable:** `monthly_sales`

This is the variable I am trying to predict and explain. It was chosen because the business question is about what drives revenue. Monthly profit was excluded because it is a downstream outcome that depends on cost structures not present in the dataset — including it would cause data leakage.

**Independent Variables used in the final model (15 total):**

| Variable | Type |
|---|---|
| marketing_spend | Numerical |
| footfall | Numerical |
| avg_discount_pct | Numerical |
| staff_count | Numerical |
| inventory_availability_pct | Numerical |
| competitor_distance_km | Numerical (median-imputed) |
| customer_rating | Numerical (median-imputed) |
| holiday_flag | Binary (0 or 1) |
| month_num | Ordinal (1, 2, 3, 4) |
| region_North | Dummy variable |
| region_South | Dummy variable |
| region_West | Dummy variable |
| store_type_Mall | Dummy variable |
| store_type_Residential | Dummy variable |
| store_type_High Street | Dummy variable |

**Excluded variables:**
- `store_id` — identifier only, no predictive value
- `month` (raw date) — converted to ordinal month_num instead
- `monthly_profit` — outcome variable, would cause leakage

---

## Regression Approach

I ran two types of regression models:

### Simple Linear Regression (5 models)
Each model uses one independent variable at a time to predict monthly_sales. This was done to understand how each variable performs on its own before combining them.

| Model | Predictor | R² | p-value | Useful? |
|---|---|---|---|---|
| M1 | footfall | 0.7363 | < 0.001 | Yes |
| M2 | marketing_spend | 0.1672 | < 0.001 | Moderate |
| M3 | avg_discount_pct | 0.0083 | 0.104 | No |
| M4 | inventory_availability_pct | 0.0131 | 0.041 | Weak |
| M5 | customer_rating | 0.0007 | 0.638 | No |

### Multiple Linear Regression (1 model)
The full model uses all 15 predictors simultaneously. This is the final model used for recommendations.

- R² = 0.8580
- Adjusted R² = 0.8510
- RMSE = 39,044
- F(15, 304) = 122.45, p < 0.001
- 11 out of 15 variables statistically significant at the 5% level

---

## Dummy Variable Approach

Two categorical variables needed to be converted into dummy variables before they could be used in regression:

**Region** (4 categories → 3 dummies)
- region_North, region_South, region_West
- Reference category: **East**

**Store Type** (4 categories → 3 dummies)
- store_type_Mall, store_type_Residential, store_type_High Street
- Reference category: **Airport**

I dropped one category from each group to avoid the dummy variable trap — a situation where perfect multicollinearity makes the regression unsolvable. The dropped category becomes the reference that all other dummies are compared against.

East and Airport were dropped because they came first alphabetically when drop-first encoding was applied. The choice of reference category does not change the model's fit or predictions — only how the coefficients are interpreted.

For example, a coefficient of +25,582 for region_West means a West store is expected to sell 25,582 more per month than a comparable East store, holding all other variables constant. Similarly, store_type_Residential = −44,580 means a Residential store sells 44,580 less per month than a comparable Airport store.

---

## Model Comparison Summary

| Model | Type | R² | Adj. R² | RMSE | Significant? |
|---|---|---|---|---|---|
| M1 — Footfall | Simple | 0.7363 | 0.7355 | 53,207 | Yes |
| M2 — Marketing Spend | Simple | 0.1672 | 0.1645 | 91,191 | Yes |
| M3 — Avg Discount % | Simple | 0.0083 | 0.0052 | 103,339 | No |
| M4 — Inventory Avail % | Simple | 0.0131 | 0.0100 | 103,099 | Marginal |
| M5 — Customer Rating | Simple | 0.0007 | -0.0024 | 103,425 | No |
| **M6 — Full MLR** | **Multiple** | **0.8580** | **0.8510** | **39,044** | **Yes** |

The multiple regression model is clearly the strongest across every metric. It explains 85.8% of sales variation compared to 73.6% for the best simple model, and its RMSE is 14,000 lower than the next best model.

---

## Final Model Selected

**M6 — Multiple Linear Regression with 15 predictors**

MMonthly_Sales = 83,070.60
  + 1.2355  × marketing_spend
  + 27.4234 × footfall
  − 41,645  × avg_discount_pct
  + 3,437.98 × staff_count
  + 3,004.91 × inventory_availability_pct
  − 3,432.03 × competitor_distance_km
  + 12,326.42 × customer_rating
  + 16,994.99 × holiday_flag
  + 3,053.86  × month_num
  + 10,114.18 × region_North
  + 21,161.90 × region_South
  + 25,581.79 × region_West
  − 11,788.30 × store_type_Mall
  − 44,579.79 × store_type_Residential
  − 24,301.92 × store_type_High Street

**Why this model was selected:**
- Highest R² (0.8580) and Adjusted R² (0.8510) of all models tested
- RMSE of 39,044 — substantially lower prediction error than simple models
- 11 of 15 predictors are statistically significant
- Overall model is highly significant: F(15, 304) = 122.45, p < 0.001
- Adjusted R² confirms the improvement is genuine and not due to overfitting

---

## Business Recommendation

Based on the regression results, the key recommendations for leadership are:

**Focus on footfall first.** It is the strongest predictor of sales across the entire dataset. Every additional store visitor is associated with approximately 27.42 more in monthly sales. Anything that drives foot traffic — local advertising, events, partnerships — is likely to pay off.

**Fix inventory gaps.** Stock availability is highly significant and directly controllable. Each 1% improvement in availability is associated with about 3,005 more in monthly sales. Improving replenishment and reducing out-of-stock situations is one of the quickest wins available.

**Review staffing at low-performing stores.** Each additional staff member is associated with about 3,438 more in monthly sales. Stores running lean on headcount may be leaving revenue unrealised.

**Invest in customer experience.** Customer rating is significant with a coefficient of +12,326 per point. What high-rated stores do differently should be identified and replicated where possible.

**Be cautious with marketing spend.** Marketing spend has a positive but small coefficient (+1.24 per unit). The residual analysis showed that stores with the highest marketing spend in a given month often had the worst prediction errors — suggesting diminishing or zero returns at extreme spend levels. Efficiency matters more than volume here.

**Prioritise Airport locations and West-region stores** for future investment. These consistently outperform other types and regions in the data.

---

## Assumptions and Limitations

**Regression assumptions made:**
- A linear relationship exists between each predictor and monthly_sales
- Residuals are approximately normally distributed (confirmed by Q-Q plot)
- No perfect multicollinearity between predictors (dummy variable trap avoided)
- Missing values in competitor_distance_km and customer_rating are missing at random

**Limitations to be aware of:**

- **Short time window** — only 4 months of data. Seasonal trends, year-on-year comparisons, and long-term patterns cannot be assessed reliably.
- **No holdout validation** — the model was fitted and evaluated on the same 320 observations. Real-world predictive accuracy on unseen data may be lower than R² = 0.858 implies.
- **Association, not causation** — regression shows which variables move together with sales, not which variables cause sales to change. Controlled experiments would be needed to confirm causation.
- **Omitted variables** — local demographics, store age, product range, competitor quality, and promotional activity are not in the dataset but likely influence sales.
- **Linear marketing assumption** — the model applies the same return per unit of marketing spend regardless of the amount spent. The residual analysis showed this breaks down at extreme spend levels, suggesting diminishing returns that the linear model cannot capture.
- **Outliers** — 12 of 320 observations have standardised residuals beyond ±2. These may reflect genuine one-off events such as closures or local incidents that the model cannot account for.
