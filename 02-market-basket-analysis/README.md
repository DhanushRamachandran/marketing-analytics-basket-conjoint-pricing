# 02 · Market Basket Analysis

## Objective
Mine a year of online-retail transactions to find the **top 25 association rules** and the **top 25 frequent bundles** (size 2 or more), for use in cross-selling and bundle promotions.

## Approach
1. **Profiling and cleaning.** 522,064 line items and 4,186 unique items. Rows with a missing `Itemname` (1,455) are dropped. Item frequencies are plotted.
2. **Basket matrix.** Line items are grouped by `BillNo` × `Itemname` and binarized into a one-hot basket matrix.
3. **Frequent itemsets.** Apriori is run with `min_support = 0.02`. FP-Growth is run on the same matrix as a cross-check.
4. **Association rules.** Rules use `confidence ≥ 0.5` and are ranked by **lift** (Apriori) and by **support** (FP-Growth).
5. **GenAI comparison.** The same task is solved with GenAI using expert prompts and using naive prompts. The outputs are compared with the hand-built pipeline.

## Results
- Apriori and FP-Growth each produce the **same 358 frequent itemsets**.
- Strongest rule: {Roses Regency Teacup, Green Regency Teacup} → {Pink Regency Teacup}, with **lift 19.35**, confidence 0.70 and support 0.03.
- Other high-lift families: Gardeners Kneeling Pads (lift 16.1) and Dolly Girl / Spaceboy lunch boxes (lift 14.5).
- Most frequent pair: *Jumbo Bag Red Retrospot* + *Jumbo Bag Pink Polkadot*, found in **4.05%** of baskets. Jumbo bags and lunch bags dominate the top-25 bundles.
- **GenAI finding:** naive prompts produced runnable code, but the rule ranking and the listing order were wrong. Expert input was needed to choose the support and confidence thresholds.

![Top 50 items](figures/top50_item_frequency.png)

## How to run
1. Get the dataset as described in [`data/README.md`](data/README.md).
2. Open and run `market_basket_analysis.ipynb` from this folder.
