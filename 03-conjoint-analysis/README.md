# 03 · Conjoint Analysis – Chocolate Preferences

## Objective
Estimate consumer **part-worth utilities** for chocolate attributes. Compare the estimation strategies, derive benefit segments, and build a **market-share simulator** for new product concepts.

## Data
`data/chocolate_conjoint_long.csv` holds the `chocolate` design from the R package **conjoint** in long format: 16 ranked profiles over 5 attributes, which are *kind* (4 levels), *price* (3), *packing* (2), *weight* (3) and *calorie* (2).

## Approach
1. **Individual-level part-worths.** OLS on an effects-coded design, with utility = −rank. Base levels are recovered through the zero-sum constraint.
2. **Aggregate part-worths.** OLS on utilities averaged across responses.
3. **Linear mixed model** (`statsmodels.mixedlm`) with random effects per respondent.
4. **Bayesian hierarchical model** (PyMC, the Python counterpart of `MCMChregress`), with convergence checks in ArviZ.
5. **Holdout validation.** Two random profiles per respondent are held out, and models are compared on MSE.
6. **Benefit segmentation.** K-Means on part-worths, with k chosen by the elbow method. The resulting personas are interpreted.
7. **Market simulator.** All 144 attribute combinations are scored per segment. Utilities are converted to shares with a multinomial-logit rule, and the top 5 concepts per segment are reported.
8. **GenAI comparison.** Every task is repeated with an LLM, and the results are reviewed critically.

## Results
- Attribute importance (aggregate): **kind 81.0%**, price 6.3%, calorie 5.0%, weight 4.9%, packing 2.8%.
- Mixed model: kind levels 2 and 4 raise utility (+4.0 and +8.0 vs. level 1, p < 0.001); calorie level 2 lowers it (−2.0, p < 0.001).
- Holdout MSE is **0.50 for both** individual and aggregate OLS. With one balanced design and one ranking source, heterogeneity is not identifiable, so the models tie.
- The Bayesian posterior means match OLS and the mixed model but have wide intervals, reflecting how little data there is.
- Three segments were identified: *"Kind-2 Loyalists"*, *"Baseline Minimalists"* and *"Flexible Kind-2 Fans"*, each with its own top-5 concepts and attribute ranking.
- **GenAI finding:** the LLM sped up new code (the MCMC model) a lot, but it could not catch conceptual errors such as profile-level vs. respondent-level estimation or MCMC divergences.

![Elbow plot](figures/kmeans_elbow_partworths.png)

## How to run
Open and run `conjoint_analysis_chocolate.ipynb` from this folder. The PyMC cells take a few minutes.
