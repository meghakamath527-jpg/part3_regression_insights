# Final Recommendation
**Project:** Store Performance Regression Analysis
**Model Used:** M6 — Multiple Linear Regression (15 predictors)
**Dependent Variable:** monthly_sales
**Dataset:** 80 stores, 4 months (Jan–Apr 2025), 320 observations

---

## Overview

Based on the regression analysis I carried out, I am writing this recommendation for leadership to help them understand which factors are driving monthly sales across stores, what they should focus on, and where they should be careful about drawing conclusions.

The final model I used (M6 — Multiple Linear Regression) explains 85.8% of the variation in monthly sales across all 320 store-month records. This is a strong result and gives us a reasonable basis to make recommendations, though there are limitations I will also explain.

---

## 1. Which Factors Appear Most Strongly Associated With Monthly Sales?

Based on the regression results, the following variables showed the strongest and most statistically reliable associations with higher monthly sales:

**Footfall (coefficient: +27.42 per visitor, p < 0.001)**
This was the single most important variable in the dataset. Every additional visitor to a store in a month is associated with about 27.42 more units in sales. It was also the best simple regression predictor on its own with an R² of 0.7363. Footfall is essentially the engine behind sales.

**Store Type — Airport stores perform best (ref category)**
Airport stores are the reference in the model, meaning all other store types are compared against them. Residential stores sell about 44,580 less per month than Airport stores on average (p < 0.001). High Street stores sell about 24,302 less (p = 0.005). This is a very large gap and is one of the strongest structural findings in the analysis.

**Region — West and South outperform East**
West-region stores sell about 25,582 more per month than East-region stores on average, holding everything else constant (p < 0.001). South stores sell about 21,162 more (p = 0.002). This suggests location matters a lot beyond just store type.

**Inventory Availability (coefficient: +3,004.91 per 1%, p < 0.001)**
Every 1% improvement in stock availability is associated with about 3,005 more in monthly sales. This was highly significant and shows that out-of-stock situations are costing stores real revenue.

**Customer Rating (coefficient: +12,326.42 per point, p = 0.006)**
Each one-point improvement in customer rating is associated with about 12,326 more in monthly sales. This is meaningful and significant, suggesting that customer experience has a measurable link to revenue.

**Holiday Flag (coefficient: +16,994.99, p = 0.007)**
Months with public holidays are associated with about 16,995 more in sales compared to regular months. This effect is consistent across the dataset.

**Staff Count (coefficient: +3,437.98 per person, p = 0.003)**
Each additional staff member is associated with about 3,438 more in monthly sales. More staff appears to translate to better service and more sales handled.

**Competitor Distance (coefficient: −3,432.03 per km, p < 0.001)**
Stores that are further from competitors actually have lower sales on average. This sounds counterintuitive but makes sense when you think about it — stores near competitors tend to be in busier commercial areas with naturally higher footfall.

---

## 2. Which Variables Should Leadership Focus On?

Based on statistical significance and the size of the coefficients, I would suggest leadership focus on the following:

**Footfall** is the top priority. It is the strongest predictor by far and leadership should ask what is being done to drive more visitors into stores. Marketing campaigns, location improvements, events, and partnerships could all be considered.

**Inventory availability** is important and also something that can be directly controlled. The data shows that stock gaps are hurting sales. Improving supply chain reliability and replenishment processes would likely have a direct positive impact.

**Staffing levels** show a clear positive association with sales. Understaffed stores appear to be missing out on revenue. Leadership should review whether lower-performing stores are adequately resourced, especially during busy periods.

**Customer rating** is significant and has a large coefficient. A one-point improvement in rating is worth about 12,326 in monthly sales. Investing in customer service training, complaint resolution, and store experience could have a real financial return.

**Location decisions** should take into account both region and store type. The data strongly suggests that Airport stores and West-region stores outperform others. Future store openings or investment decisions should consider this.

**Holiday periods** are consistently associated with higher sales. Leadership should make sure stores are well-stocked and well-staffed ahead of public holidays to maximise this natural uplift.

---

## 3. Which Variables Should Not Be Over-Interpreted?

**Average Discount Percentage (p = 0.219)**
This variable is not statistically significant in the multiple regression model. The coefficient is large and negative (−41,645) but the standard error is also very large, meaning we cannot be confident in this result. Leadership should not conclude from this analysis that discounting hurts sales or that it has no effect. The relationship is unclear and likely depends on other factors like store type or product category which are not in this dataset.

**Month Number (p = 0.144)**
There appears to be a small upward trend in sales across the four months but it is not statistically significant. This is almost certainly because four months of data is not enough to confirm a trend. Leadership should not make seasonal forecasts based on this result.

**Region North (p = 0.124)**
North stores appear to outperform East stores but this result is not statistically significant. It could be real but we do not have enough evidence to confirm it.

**Store Type Mall (p = 0.189)**
The difference between Mall and Airport stores is not statistically confirmed. Mall stores may perform similarly to Airport stores but again we cannot be certain from this data alone.

**Marketing Spend** deserves a special note here. It is statistically significant (p < 0.001) but the coefficient is only +1.24 per unit. This means each unit of marketing spend returns only about 1.24 units in sales — which is a very thin return. More importantly, the residual analysis showed that the three biggest negative residuals all came from store-months with extremely high marketing spend (above 138,000). This suggests that at high spend levels, the returns collapse completely. Leadership should not assume that spending more on marketing will always generate proportional returns.

---

## 4. What Business Actions Would I Recommend?

Based on the regression evidence, here are the specific actions I would suggest:

**Action 1 — Prioritise footfall-driving initiatives**
Since footfall is the strongest predictor of sales, any investment that brings more customers through the door is likely to pay off. This could include better signage, local advertising, in-store events, or partnerships with nearby businesses.

**Action 2 — Fix inventory gaps as a quick win**
The inventory availability coefficient is highly significant (+3,005 per 1%). If stores are averaging, say, 85% availability and could reach 92%, that is a 7% improvement which the model suggests would be associated with roughly 21,000 more in monthly sales. This is one of the most controllable variables in the dataset.

**Action 3 — Review staffing at underperforming stores**
With each extra staff member associated with about 3,438 more in monthly sales, stores that are running lean on headcount may be leaving money on the table. A staffing audit for the lowest-performing stores would be a good starting point.

**Action 4 — Invest in customer experience**
The customer rating coefficient (+12,326 per point) is significant and large. Leadership should look at what separates high-rated stores from low-rated ones and see if the lessons from top-rated stores can be replicated across the portfolio.

**Action 5 — Review marketing spend efficiency**
The analysis shows that extreme marketing spend (above 100,000 in a single month) does not appear to generate proportional returns. Leadership should look at whether marketing budgets are being allocated efficiently and whether there are diminishing returns at higher spend levels. A cap on monthly store-level marketing spend with a focus on targeting quality over quantity may be more effective.

**Action 6 — Focus future investment on West region and Airport locations**
The data consistently shows these as the strongest performers. If new stores are being planned or existing stores are being prioritised for capital investment, the evidence points toward West-region and Airport-type locations as the safest bets.

---

## 5. What Risks and Limitations Should Leadership Keep in Mind?

**Only 4 months of data**
The dataset covers January to April 2025 only. This is a short window and means we cannot say anything reliable about year-on-year trends, full seasonal cycles, or long-term patterns. The recommendations in this report are based on a snapshot, not a long-term picture.

**No causation confirmed**
The regression model shows associations between variables and sales. It does not prove that changing one variable will directly cause a change in sales. I explain this more in the next section.

**Missing variables**
There are factors that are probably important but are not in the dataset — things like local demographics, store age, product range, competitor quality, and promotional calendars. The model cannot account for these and they may be driving some of the patterns we see.

**Outliers and unusual observations**
The residual analysis identified a small number of store-months where the model predicted very differently from what actually happened. These could be due to one-off events like temporary closures, local incidents, or atypical promotions. Leadership should not make decisions based on these outlier months without investigating the context.

**The model was not tested on new data**
The regression was built and evaluated on the same 320 observations. It has not been tested on data it has never seen. In practice, the model's real-world predictive accuracy could be somewhat lower than the R² of 0.858 suggests.

**Imputed missing values**
Six values of competitor_distance_km and eight values of customer_rating were missing and filled in using the median. If these were not missing randomly — for example, if stores with very low or very high ratings were more likely to have missing data — then the coefficients for those variables could be slightly off.

---

## 6. Why Does Regression Show Association but Not Automatically Prove Causation?

This is an important point that I think is worth explaining clearly.

Regression tells us that two variables move together in a consistent pattern across the data. For example, the model shows that stores with higher footfall tend to have higher sales. But it does not tell us why that pattern exists or which direction it goes.

There are a few reasons why association does not equal causation:

**Reverse causality**
It is very likely that footfall drives sales — more visitors means more purchases. But it is also possible that high-sales stores attract more visitors because they have better products, better layouts, or better reputations. In that case, sales would be influencing footfall just as much as footfall influences sales. The regression cannot separate these two directions.

**Confounding variables**
A third variable we have not measured could be causing both the predictor and the outcome to move together. For example, stores in premium locations might have both high footfall and high sales — but the real cause of both could be the location itself, not footfall driving sales directly.

**The marketing spend example**
The model shows a positive coefficient for marketing spend. But we also saw in the residual analysis that extremely high marketing spend months had very poor actual sales. If we said marketing spend causes sales to go up, we would be misleading leadership. The relationship is more complicated than that.

**What this means in practice**
Leadership should use the regression results as a guide to where to look, not as a guarantee of what will happen. If a store improves its inventory availability from 85% to 92%, the model suggests sales will be higher — but that does not mean it will happen automatically. Other things need to stay the same, and in real business they rarely do.

The right way to confirm causation would be to run controlled experiments — for example, deliberately increasing staffing at some stores and not others, and then comparing results. The regression gives us the hypotheses to test, not the final proof.

---

## Summary

The regression analysis points clearly to footfall, store location, inventory availability, staffing, and customer rating as the main drivers of monthly sales. Leadership should focus efforts on these areas first. Marketing spend, while statistically significant, shows signs of diminishing returns at high levels and should be managed carefully. Discount percentage, month trend, and some regional and store type differences are not statistically reliable enough to act on from this dataset alone.

The model is a useful starting point for decision making but should be treated as one input among many, not as a definitive answer. Confirming the findings through operational experiments and gathering more data over a longer time period would make any decisions based on this analysis much more robust.