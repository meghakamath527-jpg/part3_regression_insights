# Model Comparison Report

## Project Information

| Item               | Details                                 |
| ------------------ | --------------------------------------- |
| Project            | Store Performance Regression Analysis   |
| Dependent Variable | `monthly_sales`                         |
| Dataset            | 80 Stores × 4 Months = 320 Observations |
| Analysis Date      | June 2025                               |

---

# Models Overview

| Model | Model Name                     | Type                       | Number of Predictors |
| ----- | ------------------------------ | -------------------------- | -------------------- |
| M1    | SLR — Footfall                 | Simple Linear Regression   | 1                    |
| M2    | SLR — Marketing Spend          | Simple Linear Regression   | 1                    |
| M3    | SLR — Avg Discount %           | Simple Linear Regression   | 1                    |
| M4    | SLR — Inventory Availability % | Simple Linear Regression   | 1                    |
| M5    | SLR — Customer Rating          | Simple Linear Regression   | 1                    |
| M6    | MLR — Full Model               | Multiple Linear Regression | 15                   |

---

# 1. Model Names and Variables Used

## M1 — Simple Linear Regression: Footfall

**Dependent Variable:** Monthly Sales

**Independent Variable:** Footfall (total visitors per month)

**Regression Equation**

Monthly Sales = 446,410.58 + 35.68 × Footfall

---

## M2 — Simple Linear Regression: Marketing Spend

**Dependent Variable:** Monthly Sales

**Independent Variable:** Marketing Spend

**Regression Equation**

Monthly Sales = 560,777.35 + 2.13 × Marketing Spend

---

## M3 — Simple Linear Regression: Average Discount Percentage

**Dependent Variable:** Monthly Sales

**Independent Variable:** Average Discount Percentage

**Regression Equation**

Monthly Sales = 697,835.63 − 138,730.45 × Avg Discount %

---

## M4 — Simple Linear Regression: Inventory Availability Percentage

**Dependent Variable:** Monthly Sales

**Independent Variable:** Inventory Availability Percentage

**Regression Equation**

Monthly Sales = 484,814.26 + 2,217.83 × Inventory Availability %

---

## M5 — Simple Linear Regression: Customer Rating

**Dependent Variable:** Monthly Sales

**Independent Variable:** Customer Rating

**Regression Equation**

Monthly Sales = 701,366.86 − 5,284.87 × Customer Rating

*Customer Rating contained 8 missing values which were median-imputed before analysis.*

---

## M6 — Multiple Linear Regression: Full Model

### Numerical Variables

* marketing_spend
* footfall
* avg_discount_pct
* staff_count
* inventory_availability_pct
* competitor_distance_km
* customer_rating
* holiday_flag
* month_num

### Region Dummy Variables (Reference Category: East)

* region_North
* region_South
* region_West

### Store Type Dummy Variables (Reference Category: Airport)

* store_type_Mall
* store_type_Residential
* store_type_High Street

*Missing values were median-imputed for competitor_distance_km (6 records) and customer_rating (8 records).*

---

# 2. Model Performance Comparison

| Model                         | R²     | Adjusted R² | RMSE    | Interpretation                    |
| ----------------------------- | ------ | ----------- | ------- | --------------------------------- |
| M1 — Footfall                 | 0.7363 | 0.7355      | 53,207  | Strong explanatory power          |
| M2 — Marketing Spend          | 0.1672 | 0.1645      | 91,191  | Weak standalone predictor         |
| M3 — Avg Discount %           | 0.0083 | 0.0052      | 103,339 | No meaningful explanatory power   |
| M4 — Inventory Availability % | 0.0131 | 0.0100      | 103,099 | Very weak predictor               |
| M5 — Customer Rating          | 0.0007 | -0.0024     | 103,425 | No detectable linear relationship |
| M6 — Full Model               | 0.8580 | 0.8510      | 39,044  | Strongest model                   |

## Key Finding

The best simple regression model (M1) explains 73.6% of sales variation, while the full multiple regression model (M6) explains 85.8%. This represents an improvement of **12.2 percentage points** in explanatory power. The increase in Adjusted R² confirms that the improvement is driven by meaningful predictors rather than simply adding more variables.

---

# 3. Significant Variables

## Simple Regression Models

| Model | Variable                 | Coefficient | p-value | Significant |
| ----- | ------------------------ | ----------- | ------- | ----------- |
| M1    | Footfall                 | +35.68      | <0.001  | Yes         |
| M2    | Marketing Spend          | +2.13       | <0.001  | Yes         |
| M3    | Avg Discount %           | -138,730    | 0.104   | No          |
| M4    | Inventory Availability % | +2,218      | 0.041   | Marginal    |
| M5    | Customer Rating          | -5,285      | 0.638   | No          |

---

## Multiple Regression Model (M6)

### Statistically Significant Variables

| Variable                 | Coefficient              | p-value |
| ------------------------ | ------------------------ | ------- |
| Footfall                 | +27.42 per visitor       | <0.001  |
| Marketing Spend          | +1.24 per unit           | <0.001  |
| Inventory Availability % | +3,005 per 1%            | <0.001  |
| Competitor Distance (km) | -3,432 per km            | <0.001  |
| Region West              | +25,582 vs East          | <0.001  |
| Store Type Residential   | -44,580 vs Airport       | <0.001  |
| Staff Count              | +3,438 per employee      | 0.003   |
| Region South             | +21,162 vs East          | 0.002   |
| Customer Rating          | +12,326 per rating point | 0.006   |
| Holiday Flag             | +16,995                  | 0.007   |
| Store Type High Street   | -24,302 vs Airport       | 0.005   |

### Non-Significant Variables

| Variable        | p-value |
| --------------- | ------- |
| Avg Discount %  | 0.219   |
| Month Number    | 0.144   |
| Region North    | 0.124   |
| Store Type Mall | 0.189   |
| Intercept       | 0.065   |

---

# 4. Business Interpretation

## M1 — Footfall

Footfall is the strongest standalone predictor of sales.

**Business Insight:**
Increasing store traffic by 500 visitors is associated with approximately 17,840 additional monthly sales.

---

## M2 — Marketing Spend

Marketing spend has a positive impact on sales but explains only a small portion of overall variation.

**Business Insight:**
Marketing contributes to sales growth but should not be used as the sole planning metric.

---

## M3 — Average Discount %

No statistically significant relationship was identified.

**Business Insight:**
Discounting alone does not reliably increase sales and may depend on additional factors such as store type and customer segment.

---

## M4 — Inventory Availability %

Inventory availability has a weak but positive relationship with sales.

**Business Insight:**
Persistent stock shortages may reduce sales opportunities, although inventory alone is not a strong predictor.

---

## M5 — Customer Rating

No significant standalone relationship was identified.

**Business Insight:**
Customer ratings likely influence sales indirectly through other factors rather than through a direct linear relationship.

---

## M6 — Full Multiple Regression Model

The full model provides the most comprehensive explanation of store performance.

### Key Business Findings

* West-region stores outperform East-region stores by approximately 25,582 in monthly sales.
* South-region stores outperform East-region stores by approximately 21,162 in monthly sales.
* Each additional employee contributes approximately 3,438 in monthly sales.
* Each 1% increase in inventory availability contributes approximately 3,005 in monthly sales.
* Holiday periods increase monthly sales by approximately 16,995.
* Marketing investments generate positive sales returns but work best when combined with strong operational performance.
* Airport stores outperform Residential and High Street store formats.

---

# 5. Assumptions and Limitations

## General Limitations

* Only four months of data (January–April 2025) were available.
* Seasonal effects cannot be fully evaluated.
* All models assume linear relationships.
* Interaction effects between variables were not included.
* Correlation does not imply causation.

---

## Simple Regression Limitations

* Omitted variable bias may overstate coefficients.
* Most simple regression models explain very little variation in sales.
* Suitable for understanding individual relationships but not for forecasting.

---

## Multiple Regression Limitations

* Important factors such as demographics, store age, promotions, and competitor quality were unavailable.
* Missing values were median-imputed and may introduce bias.
* Potential multicollinearity exists between footfall and staff count.
* Approximately 16 observations contained large residuals.
* No holdout or validation dataset was used, so performance on unseen data may be lower.

---

# Final Recommendation

The **Multiple Linear Regression Model (M6)** should be used for forecasting and business decision-making.

### Reasons

* Highest R² (85.8%)
* Lowest RMSE (39,044)
* Eleven statistically significant predictors
* Strong business interpretability
* Provides actionable insights across operations, staffing, inventory management, location strategy, marketing effectiveness, and seasonality

The simple regression models are useful for understanding individual relationships but should not be relied upon for forecasting or resource allocation decisions.
