# 01 · Boat Market Segmentation

**Question:** which customer segments exist among boat owners, and how should each one be marketed to?

## Data
A survey of **2,813 boat owners** covering attitudes, boat usage, spending, brand perception and demographics. The file is not included. See [`data/README.md`](data/README.md).

## Approach
1. **Exploration and cleaning.** Distributions, most common answers, and mapping question codes to readable names.
2. **Feature selection.** Brand-rating and future-intent questions are removed, leaving **49 variables**. Variance, correlation and PCA checks follow. No pair of variables has a correlation above 0.85.
3. **Method comparison.** K-Modes, hierarchical clustering, LCA, Gaussian mixtures, HDBSCAN and K-Means were considered. **K-Modes** was chosen because most survey answers are categorical. The notebook keeps the K-Modes work.
4. **Final model.** Age, income, price and boating days are binned, and K-Modes with **k = 5** is fitted on a reduced set of features, with the elbow plot used to pick k.
5. **Validation.** 80/20 train/test split, comparing segment sizes.
6. **GenAI comparison.** The same task is repeated with an LLM and the answers are reviewed.

## Results

| Segment | Profile | Marketing focus |
|---|---|---|
| Value-Conscious Traditionalists | Low spend, lower income, older | Discounts, safety, reliability |
| Casual Water Sports Enthusiasts | Low spend, enjoy water sports | Entry-level bundles, seasonal offers |
| Performance-Driven Enthusiasts | Medium to high spend, enjoy water sports | Premium upgrades, club membership |
| Young Power Boaters | Young, frequent, advanced, high-horsepower boats | Events, skill challenges, social content |
| Committed Lifestyle Boaters | Medium to high spend, frequent, mid-age | Loyalty programmes, VIP access |

Segment sizes are similar in both samples: 21.7 / 26.2 / 17.8 / 20.3 / 14.0% in training and 22.7 / 28.8 / 14.9 / 19.9 / 13.7% in test.

| Elbow plot | Train vs. test segment sizes |
|---|---|
| ![Elbow](figures/kmodes_elbow.png) | ![Distribution](figures/train_test_segment_distribution.png) |

![Correlation heatmap](figures/correlation_heatmap.png)

## Limitations
- The five segments account for **23.1%** of the total dissimilarity, so there is a lot of variation inside each one.
- The elbow is gradual. Five segments is a judgement that balances fit with usable personas.
- The LLM's example code runs on randomly generated data, not the survey, so its six personas are illustrative only.

## How to run
1. Add the survey file as described in [`data/README.md`](data/README.md).
2. Open and run `boat_market_segmentation.ipynb` from this folder. K-Modes takes a few minutes.
