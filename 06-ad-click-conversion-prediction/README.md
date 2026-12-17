# 06 · Predicting Ad Click-Throughs and Conversions

**Question:** can campaign data predict which ads get high click-throughs and which ones lead to sales?

## Data

| Dataset | Size | Targets |
|---|---|---|
| Social media advertising | 300,000 campaigns × 16 columns | Clicks above the median, conversion rate above the median |
| Digital retail media | 19,735 ad placements × 11 columns (May to Aug 2016) | Clicks above the median, any units sold (3.9% of rows) |

The files are not included. See [`data/README.md`](data/README.md).

## Approach
1. **Four prediction tasks:** clicks and conversions, on each dataset, set up as binary classification.
2. **Preprocessing.** Label encoding for categorical fields, scaling for logistic regression, and a stratified 70/30 split.
3. **Models.** Logistic Regression, Random Forest and Gradient Boosting per task, **12 models** in total. Balanced class weights are used for the first two on the rare units-sold target.
4. **Drivers.** Feature importance from the best tree model for the two tasks that worked.

## Results

| Task | Best model | Accuracy | ROC-AUC |
|---|---|---|---|
| Clicks, social media | Random Forest / Gradient Boosting | 1.000 | 1.000 |
| Clicks, digital retail | Gradient Boosting | 0.557 | 0.570 |
| Conversion rate, social media | None better than chance | 0.536 | 0.501 |
| **Units sold, digital retail** | **Gradient Boosting** | **0.971** | **0.911** |

- **What drives sales:** content category (35.9%), website or ad network (26.0%) and media cost (22.3%) make up about 84% of feature importance.

![Feature importance](figures/feature_importance.png)

## How to read these numbers
- **The units-sold model is the useful one, but its 97.1% accuracy flatters it.** Only 3.9% of placements led to a sale, so always predicting "no sale" would score about 96%. ROC-AUC (0.911), precision (0.73) and recall (0.41) describe it better.
- **The perfect click scores are a warning sign, not a success.** Clicks in the social media data can be worked out almost exactly from impressions, duration and cost, which suggests the data is synthetic. Expect much lower scores on real campaigns.
- **Two of the four tasks did not work.** The available features carry little or no signal for retail clicks or for social media conversion rate.

## How to run
1. Add the two data files as described in [`data/README.md`](data/README.md).
2. Open and run `ad_click_conversion_prediction.ipynb` from this folder.

(The notebook was rebuilt from its saved HTML export. The code and outputs are unchanged, apart from file paths.)
