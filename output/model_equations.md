# Model Equations

## Simple Regression Equations

These are the five simple regression models I ran. Each one uses only one variable at a time to predict monthly sales.

---

### Model 1 — Footfall

**Monthly_Sales = 446,410.58 + 35.68 × Footfall**

- The number 446,410.58 is the intercept. It is what the model predicts when footfall is zero, which is not really useful on its own but is needed for the equation to work.
- The number 35.68 is the coefficient for footfall. This means for every one extra visitor that comes into the store in a month, sales go up by about 35.68 units on average.
- This was the best simple model I ran. R² = 0.7363, meaning footfall alone explains about 73.6% of the variation in monthly sales.

---

### Model 2 — Marketing Spend

**Monthly_Sales = 560,777.35 + 2.13 × Marketing_Spend**

- The intercept is 560,777.35.
- The coefficient 2.13 means that for every extra unit spent on marketing, sales increase by about 2.13 units. So the return on marketing spend is positive but not very large.
- R² = 0.1672, so marketing spend alone only explains about 16.7% of the variation in sales. It is significant but not a strong predictor on its own.

---

### Model 3 — Average Discount Percentage

**Monthly_Sales = 697,835.63 − 138,730.45 × Avg_Discount_%**

- The coefficient is negative (−138,730.45), which suggests that higher discounts are associated with lower sales. However, this result was not statistically significant (p = 0.104), so I cannot rely on it.
- R² = 0.0083, which means less than 1% of sales variation is explained by discount percentage. This variable is basically useless on its own.

---

### Model 4 — Inventory Availability %

**Monthly_Sales = 484,814.26 + 2,217.83 × Inventory_Availability_%**

- The coefficient 2,217.83 means that for every 1% improvement in stock availability, sales go up by about 2,218 units.
- The relationship is marginally significant (p = 0.041) but the R² is only 0.0131. So while there is a small effect, it is not very useful as a standalone predictor.

---

### Model 5 — Customer Rating

**Monthly_Sales = 701,366.86 − 5,284.87 × Customer_Rating**

- The coefficient here is actually negative which does not make much business sense. You would expect higher-rated stores to sell more, not less.
- The p-value is 0.638 which means this result is not statistically significant at all. R² is almost zero (0.0007). Customer rating has no meaningful linear relationship with sales when looked at on its own.
- I think the reason is that customer rating works together with other variables like store type and region, not independently.

---

## Multiple Regression Equation

This is the full model (M6) which uses all 15 predictors at the same time.

```
Monthly_Sales = 83,070.60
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
```

R² = 0.8580 | Adjusted R² = 0.8510 | F(15, 304) = 122.45, p < 0.001

---

## Explanation of Each Coefficient

**Intercept — 83,070.60**
This is the starting point of the equation. It is the predicted sales when all variables are zero. In practice no store has zero footfall or zero staff, so this number does not have a direct business meaning. It is just needed to make the equation balance.

**marketing_spend — +1.2355**
For every extra unit spent on marketing, monthly sales go up by about 1.24 units. So marketing spend does have a positive effect on sales, but it is quite small. It suggests marketing works best when combined with other factors like high footfall rather than on its own.

**footfall — +27.4234**
This is one of the most important variables. For every additional visitor that comes into the store in a month, sales increase by about 27.42 units. Getting more people through the door is one of the biggest things a store can do to increase sales.

**avg_discount_pct — −41,645**
Higher discounts are associated with lower sales in this model. However the p-value for this variable is 0.219 which means it is not statistically significant. The coefficient is large but the standard error is also very large, so I would not read too much into this result.

**staff_count — +3,437.98**
Each additional staff member is associated with about 3,438 more in monthly sales. This makes sense because more staff means better service, shorter queues, and the ability to handle more customers at peak times.

**inventory_availability_pct — +3,004.91**
For every 1% improvement in stock availability, sales go up by about 3,005 units. This shows that when products are out of stock, sales are lost. Keeping shelves stocked has a real and measurable effect on revenue.

**competitor_distance_km — −3,432.03**
This one is a bit surprising at first. The negative sign means that stores which are further away from competitors actually have lower sales, not higher. One explanation is that stores close to competitors tend to be in busier commercial areas with more overall footfall, so the proximity to competition is actually a sign of a good location rather than a threat.

**customer_rating — +12,326.42**
For every one point improvement in customer rating (on the 1–5 scale), monthly sales go up by about 12,326 units. This is significant (p = 0.006) and shows that how customers feel about a store does translate into real sales differences.

**holiday_flag — +16,994.99**
In months that include a public holiday, sales are on average about 16,995 units higher compared to non-holiday months. This makes sense as people tend to shop more during holiday periods.

**month_num — +3,053.86**
There is a small positive trend across the four months in the dataset — each month, sales go up by about 3,054 units on average. However this variable is not statistically significant (p = 0.144) which is probably because we only have four months of data. Not enough to confirm a proper trend.

---

## Explanation of Dummy Variables

Two of the variables in the dataset are categorical — meaning they are not numbers, they are labels:

- **region** — four categories: East, North, South, West
- **store_type** — four categories: Airport, High Street, Mall, Residential

Regression equations can only work with numbers, so I had to convert these into dummy variables. A dummy variable is just a 0 or 1 column that indicates whether a store belongs to a particular group.

For example, region_North = 1 means the store is in the North region. region_North = 0 means it is not.

I created three dummies for region and three for store_type — not four. The reason I dropped one from each group is to avoid what is called the dummy variable trap. If I included all four region dummies, one could always be predicted from the other three, which causes a mathematical problem in the regression. So one category from each group is left out and becomes the reference.

---

## Reference Category

**For region — the reference category is East.**
This means all the region coefficients are comparisons against East-region stores. So when the equation says region_West = +25,581.79, it means a West store is expected to sell 25,582 more per month than a similar East store, all else being equal.

**For store_type — the reference category is Airport.**
All store type coefficients are compared to Airport stores. So store_type_Residential = −44,579.79 means a Residential store sells about 44,580 less per month than a similar Airport store on average.

East and Airport were chosen as references simply because they came first alphabetically when the dummy encoding was applied. The choice of reference category does not affect the model's predictions or overall fit — it only affects how the coefficients are interpreted.

---

## Final Model Selected

**The final model I am selecting is M6 — the Multiple Linear Regression model with all 15 predictors.**

The equation is:

```
Monthly_Sales = 83,070.60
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
```

---

## Reason for Selecting the Final Model

The main reason I chose the multiple regression model over any of the simple models is that it is simply much better at explaining what drives monthly sales.

The best simple model (footfall only) had an R² of 0.7363. The multiple regression model has an R² of 0.8580. That is a jump of over 12 percentage points, which is quite significant. In plain terms it means the full model explains about 85.8% of the variation in monthly sales across all 320 store-month records, while the footfall-only model leaves much more unexplained.

The Adjusted R² of 0.8510 is also important here. Adjusted R² penalises the model for adding extra variables that do not actually help. The fact that it is still very high (0.8510) tells me the additional variables I included are genuinely useful, not just inflating the R² by chance.

From a business perspective, it also makes more sense to use the full model. Sales in a store are not driven by just one thing. They depend on how many people walk in, how well the store is staffed, whether products are available, what region the store is in, and many other factors at the same time. A model that only uses footfall is too simple for real decision making.

The multiple regression model also passes the overall significance test with F(15, 304) = 122.45 and p < 0.001, which means the model as a whole is statistically valid and not just the result of chance.

Out of the 15 variables, 11 are statistically significant at the 5% level. The four that are not significant (avg_discount_pct, month_num, region_North, store_type_Mall) are still reasonable to keep in the model because they contribute to the overall structure and their exclusion would not meaningfully improve things.

In summary, the multiple regression model is more accurate, more complete, and more useful for making actual business decisions about store performance.