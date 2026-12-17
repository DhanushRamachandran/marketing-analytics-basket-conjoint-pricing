# 04 · Price Elasticity & Competitive Map – Canned Tuna

## Objective
Build a **competitive map** of the canned-tuna category from the price elasticity of **sales** and of **market share**, and turn it into pricing and promotion recommendations for a category manager.

## Data
`data/tuna.csv` holds Dominick's Finer Foods weekly scanner data for 7 canned-tuna brands over 338 weeks (the `tuna` dataset from the R package **bayesm**).

| Columns | Meaning |
|---|---|
| `WEEK` | week index |
| `MOVE1..7` | unit sales per brand |
| `NSALE1..7` | in-store promotion (sale) indicator |
| `LPRICE1..7` | log retail price |
| `LWHPRIC1..7` | log wholesale price |
| `FULLCUST` | total store traffic |

## Approach
1. **EDA.** Distributions, outliers, correlations and bivariate plots.
2. **Calendar features.** Year, quarter and month are derived from the week index and used as fixed effects.
3. **Own-price elasticity.** A log-log OLS per brand, `log(MOVE_i) ~ LPRICE_i + C(YEAR) + C(MONTH)`, with HC3 robust standard errors.
4. **Cross-price model.** Each brand's log sales are regressed on all 7 log prices plus time effects (OLS/GLS).
5. **Market-share model.** Weekly share is regressed on all 7 log prices to measure share sensitivity.
6. **GenAI pooled model.** A long-format panel `log_sales ~ log_price * C(brand) + C(WEEK)` (R² = 0.787) and a matching share model (R² = 0.806). These give brand-specific elasticities, which are plotted as a 2-D competitive map.
7. **Client deliverable.** A pricing and promotion strategy report (`reports/`).

## Results

| Brand | Own-price elasticity (OLS, FE) | Own-price coef. (cross-price GLS) | Share-model price coef. |
|---|---|---|---|
| 1 | −4.49 | −4.53 | −1.16 |
| 2 | −5.40 | −5.26 | −1.01 |
| 3 | −6.08 | −7.03 | −0.26 |
| 4 | −5.27 | −5.41 | −1.06 |
| 5 | −5.06 | −5.07 | −0.34 |
| 6 | −3.89 | −4.03 | −0.12 |
| 7 | −5.04 | −5.12 | −0.82 |

- The whole category is highly price-elastic. Per-brand models put own-price elasticity between −3.9 and −7.0. The pooled brand × price model used for the competitive map and the report ranges from about −7 (Brands 3 and 5) to about −2.5 to −3 (Brands 6 and 7).
- The strategy report sorts brands into **commodity / price-war** brands (5, 3), **mainstream** brands (1, 2, 4) and brands with **relative pricing power** (6, 7). It recommends a tier-specific promotion depth and frequency for each.

![Competitive map](figures/competitive_map_sales_vs_share_elasticity.png)

## How to run
Open and run `tuna_price_elasticity_competitive_map.ipynb` from this folder. The bivariate-plot cell creates about 870 scatter plots, and its saved output was removed to keep the notebook small.
