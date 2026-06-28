# Model Comparison Report
**Project:** Store Performance Regression Analysis  
**Dependent Variable:** `monthly_sales`  
**Dataset:** 80 stores × 4 months = 320 observations  
**Date:** June 2025

---

## Models Overview

| # | Model Name | Type | Predictors |
|---|---|---|---|
| M1 | SLR — Footfall | Simple Linear Regression | 1 |
| M2 | SLR — Marketing Spend | Simple Linear Regression | 1 |
| M3 | SLR — Avg Discount % | Simple Linear Regression | 1 |
| M4 | SLR — Inventory Availability % | Simple Linear Regression | 1 |
| M5 | SLR — Customer Rating | Simple Linear Regression | 1 |
| M6 | MLR — Full Model | Multiple Linear Regression | 15 |

---

## 1. Model Names & Variables Used

### M1 — SLR: Footfall
- **Dependent variable:** `monthly_sales`
- **Independent variable:** `footfall` (total visitors per month)
- **Equation:** Monthly_Sales = 446,410.58 + 35.68 × Footfall

### M2 — SLR: Marketing Spend
- **Dependent variable:** `monthly_sales`
- **Independent variable:** `marketing_spend` (£ spent on marketing per month)
- **Equation:** Monthly_Sales = 560,777.35 + 2.13 × Marketing_Spend

### M3 — SLR: Avg Discount %
- **Dependent variable:** `monthly_sales`
- **Independent variable:** `avg_discount_pct` (proportion of sales discounted)
- **Equation:** Monthly_Sales = 697,835.63 − 138,730.45 × Avg_Discount_%

### M4 — SLR: Inventory Availability %
- **Dependent variable:** `monthly_sales`
- **Independent variable:** `inventory_availability_pct` (% of stock available)
- **Equation:** Monthly_Sales = 484,814.26 + 2,217.83 × Inventory_Availability_%

### M5 — SLR: Customer Rating
- **Dependent variable:** `monthly_sales`
- **Independent variable:** `customer_rating` (1–5 scale; 8 missing values median-imputed)
- **Equation:** Monthly_Sales = 701,366.86 − 5,284.87 × Customer_Rating

### M6 — MLR: Full Model
- **Dependent variable:** `monthly_sales`
- **Independent variables (15):**
  - *Numerical (9):* `marketing_spend`, `footfall`, `avg_discount_pct`, `staff_count`, `inventory_availability_pct`, `competitor_distance_km`*, `customer_rating`*, `holiday_flag`, `month_num`
  - *Dummy — Region (3, ref: East):* `region_North`, `region_South`, `region_West`
  - *Dummy — Store Type (3, ref: Airport):* `store_type_Mall`, `store_type_Residential`, `store_type_High Street`

> *Median-imputed for 6 (competitor_distance_km) and 8 (customer_rating) missing values respectively.

---

## 2. R-Squared Comparison — Explanatory Power

| Model | R² | Adjusted R² | RMSE (£) | Interpretation |
|---|---|---|---|---|
| M1 — Footfall | 0.7363 | 0.7355 | 53,207 | Footfall alone explains 73.6% of sales variance |
| M2 — Marketing Spend | 0.1672 | 0.1645 | 91,191 | Marketing explains only 16.7% — weak standalone |
| M3 — Avg Discount % | 0.0083 | 0.0052 | 103,339 | Less than 1% explained — no useful signal |
| M4 — Inventory Avail % | 0.0131 | 0.0100 | 103,099 | Only 1.3% explained — marginally detectable |
| M5 — Customer Rating | 0.0007 | −0.0024 | 103,425 | Effectively 0% — no linear relationship |
| **M6 — Full MLR** | **0.8580** | **0.8510** | **39,044** | **85.8% explained — by far the strongest model** |

**Key finding:** Moving from the best SLR (M1, R²=0.736) to the full MLR (M6, R²=0.858) adds 12.2 percentage points of explanatory power. The Adjusted R² confirms this improvement is genuine and not a result of simply adding more variables.

---

## 3. Significant Variables (p < 0.05)

### Simple Regression Models

| Model | Variable | Coefficient | p-value | Significant? |
|---|---|---|---|---|
| M1 | footfall | +35.68 | < 0.001 | ✔ Yes |
| M2 | marketing_spend | +2.13 | < 0.001 | ✔ Yes |
| M3 | avg_discount_pct | −138,730 | 0.104 | ✘ No |
| M4 | inventory_avail_% | +2,218 | 0.041 | ✔ Marginal |
| M5 | customer_rating | −5,285 | 0.638 | ✘ No |

### Multiple Regression Model (M6) — Significant Variables

| Variable | Coefficient (£) | p-value | Stars |
|---|---|---|---|
| footfall | +27.42 /visitor | < 0.001 | *** |
| marketing_spend | +1.24 /£ | < 0.001 | *** |
| inventory_availability_pct | +3,005 /1% | < 0.001 | *** |
| competitor_distance_km | −3,432 /km | < 0.001 | *** |
| region_West | +25,582 vs East | < 0.001 | *** |
| store_type_Residential | −44,580 vs Airport | < 0.001 | *** |
| staff_count | +3,438 /person | 0.003 | ** |
| region_South | +21,162 vs East | 0.002 | ** |
| customer_rating | +12,326 /point | 0.006 | ** |
| holiday_flag | +16,995 | 0.007 | ** |
| store_type_High Street | −24,302 vs Airport | 0.005 | ** |

### Non-significant in M6 (p ≥ 0.05)

| Variable | p-value | Reason |
|---|---|---|
| avg_discount_pct | 0.219 | Large coefficient but imprecise — very wide standard error |
| month_num | 0.144 | Only 4 months of data; trend unconfirmed |
| region_North | 0.124 | Positive but estimate too imprecise |
| store_type_Mall | 0.189 | Not meaningfully different from Airport stores |
| Intercept | 0.065 | Expected — no practical meaning at predictor=0 baseline |

---

## 4. Business Usefulness

### M1 — SLR: Footfall 
**Useful for:** Quick operational decisions. A store manager can directly use this:  
*"If I can drive 500 more visitors this month, I expect ≈ £17,840 more in sales."*  
Simple, interpretable, and statistically strong. Best standalone predictor.

### M2 — SLR: Marketing Spend 
**Useful for:** Basic ROI check. Every £1 of marketing returns ≈ £2.13 in sales.  
However, R²=0.167 means 83% of sales variation is unexplained — marketing alone is insufficient for planning.

### M3 — SLR: Avg Discount % 
**Not useful.** Not statistically significant. Cannot reliably conclude that discounting drives or reduces sales in isolation. Discounting effect is likely dependent on store type and context.

### M4 — SLR: Inventory Availability % 
**Marginally useful** as a warning indicator only. The relationship is statistically borderline (p=0.041) and practically weak (R²=0.013). Useful to flag that persistent stock gaps are correlated with lower sales, but not for forecasting.

### M5 — SLR: Customer Rating 
**Not useful** as a standalone predictor. No significant relationship detected. Customer rating likely interacts with other variables (store type, region) rather than having a direct linear effect on sales.

### M6 — MLR: Full Model 
**Highly useful for business decision-making.** With R²=0.858 and 11 significant variables, this model supports:

- **Store investment decisions:** Airport and West-region stores consistently outperform — new store location strategy should prioritise these.
- **Staffing:** Each additional staff member adds ≈£3,438/month — supports case for adequate staffing levels.
- **Inventory management:** Each 1% improvement in availability adds ≈£3,005 — quantifies the cost of stockouts.
- **Marketing ROI:** £1 in marketing generates ≈£1.24 in sales — positive but modest, suggesting marketing works best as a complement to footfall and operations.
- **Seasonal planning:** Holiday months add ≈£16,995 — supports argument for seasonal staffing and stock increases.
- **Competitor proximity:** Stores near competitors benefit from shared footfall clusters — do not avoid high-competition locations.

---

## 5. Limitations

### All Models
- **Cross-sectional + short panel:** Only 4 months of data (Jan–Apr 2025). No year-on-year comparison is possible. Seasonal patterns cannot be fully distinguished from random variation over such a short window.
- **Linearity assumed:** All models assume a straight-line relationship between each predictor and sales. Non-linear effects (e.g. diminishing returns on marketing spend) are not captured.
- **No interaction terms:** The effect of discount may differ by store type; marketing ROI may vary by region. These interaction effects are not modelled.
- **Causation vs correlation:** A high R² does not prove causation. Footfall drives sales, but high-sales stores may also attract more visitors — reverse causality cannot be ruled out with this data.

### Simple Regression Models (M1–M5)
- **Omitted variable bias:** Each SLR omits all other predictors. The footfall coefficient in M1 (+£35.68) partly captures the effect of staff, store type, and region — all of which correlate with footfall. It is overstated relative to M6 (+£27.42).
- **Low explanatory power (M2–M5):** Models M2–M5 explain between 0.07% and 16.7% of sales variation. These are too weak for practical forecasting.

### Multiple Regression Model (M6)
- **Missing variables not modelled:** Competitor quality, local demographics, store age, and promotional events are not in the dataset and are likely influential.
- **Missing data imputation:** 6 values of `competitor_distance_km` and 8 of `customer_rating` were median-imputed. If these are not missing at random, the estimates for those coefficients may be biased.
- **Multicollinearity risk:** `footfall` and `staff_count` are correlated (larger stores have more staff and more visitors). This may inflate standard errors for both coefficients, making them appear less significant than they are individually.
- **Residual outliers:** Approximately 16 observations have standardised residuals beyond ±2. These may represent genuinely atypical store-months (e.g. renovation, local event) that the model cannot account for.
- **Generalisability:** The model is trained and tested on the same 320 observations. No holdout validation set was used. Predictive accuracy on unseen data may be lower than R²=0.858 implies.

---

## Summary Recommendation

> **Use the Multiple Regression model (M6) for all business decisions.** It is statistically robust, explains 85.8% of sales variation, and provides actionable coefficients for 11 variables covering operations, location, staffing, and seasonality. The simple regression models are useful for explaining individual relationships in isolation but should not be used for forecasting or resource planning.
