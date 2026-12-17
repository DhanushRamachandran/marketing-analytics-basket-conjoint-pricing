# Marketing Analytics: Market Basket, Conjoint and Pricing

> Applied marketing science in Python: market basket analysis, conjoint analysis with market simulation, price-elasticity competitive mapping, and text-mined brand perception. Each analysis was also re-run with Generative AI tools to judge where data-science judgment adds value.

Coursework from the **Marketing Analytics** course in the MS in Applied Data Science program at **The University of Chicago** (Winter 2026). Each folder is self-contained, with a notebook, its data (or instructions to obtain it), result figures and a short README.

---

## Assignments

| # | Topic | Business question | Techniques | Key result |
|---|---|---|---|---|
| 01 | Market segmentation (boat owners survey) | Which needs-based segments exist in the boating market? | PCA, K-Modes clustering, persona profiling | Published separately: [Survey-Based-Boating-MarketSegmentation-](https://github.com/DhanushRamachandran/Survey-Based-Boating-MarketSegmentation-) |
| 02 | [Market basket analysis](02-market-basket-analysis/) | Which products are bought together, and which bundles should be promoted? | One-hot baskets, Apriori, FP-Growth, support / confidence / lift | 358 frequent itemsets (min support 2%); strongest rule lift = 19.35 (Regency teacup sets) |
| 03 | [Conjoint analysis](03-conjoint-analysis/) | Which chocolate attributes drive preference, and what share would new concepts win? | Effects-coded OLS part-worths, aggregate OLS, linear mixed model, Bayesian hierarchical model (PyMC), K-Means benefit segments, logit share simulator | *Kind* explains 81% of attribute importance; individual and aggregate models tie on holdout MSE (0.50) |
| 04 | [Price-elasticity competitive map](04-price-elasticity-competitive-map/) | How price-sensitive is each canned-tuna brand, and where does each brand sit competitively? | Log-log demand models, year/month fixed effects, HC3 robust SEs, cross-price GLS, market-share models | Own-price elasticities from -3.89 to -6.08; client pricing-strategy report |
| 05 | [Brand review text mining](05-brand-review-text-mining/) | Can online reviews produce brand maps and delighters/disappointers lists? | Text cleaning, TF-IDF, word clouds, LDA topic models (perplexity), K-Means + PCA | LDA perplexity lowest at k = 2; concluded that review data alone cannot give a reliable brand map |

Every assignment ends with a **"Data Science vs. GenAI"** comparison: the task is solved (1) by hand, (2) with GenAI guided by data-science prompts, and (3) with GenAI and naive prompts. The outcomes are compared to show where expert judgment was needed, for example support thresholds, effects coding, identifiability and sampling bias.

## Repository Structure

```
marketing-analytics-basket-conjoint-pricing/
├── README.md
├── requirements.txt
├── .gitignore
├── 02-market-basket-analysis/
│   ├── README.md
│   ├── market_basket_analysis.ipynb
│   ├── data/README.md                     # download instructions (dataset not versioned)
│   └── figures/top50_item_frequency.png
├── 03-conjoint-analysis/
│   ├── README.md
│   ├── conjoint_analysis_chocolate.ipynb
│   ├── data/chocolate_conjoint_long.csv
│   └── figures/kmeans_elbow_partworths.png
├── 04-price-elasticity-competitive-map/
│   ├── README.md
│   ├── tuna_price_elasticity_competitive_map.ipynb
│   ├── data/tuna.csv
│   ├── figures/competitive_map_sales_vs_share_elasticity.png
│   └── reports/tuna_category_pricing_strategy_report.pdf
└── 05-brand-review-text-mining/
    ├── README.md
    ├── brand_review_text_mining.ipynb
    ├── data/                              # small samples; full Kaggle file not versioned
    └── figures/                           # word clouds, LDA perplexity, brand map
```

## Data

| Assignment | Dataset | Size | Included? |
|---|---|---|---|
| 02 | Online retail transactions (Kaggle *Market Basket Analysis*) | 522,064 rows · 7 columns | No, see [`02-market-basket-analysis/data/README.md`](02-market-basket-analysis/data/README.md) |
| 03 | `chocolate` data from the R package **conjoint** (16 profiles × 5 attributes) | < 1 KB | Yes |
| 04 | Dominick's canned tuna weekly scanner data (`tuna` from the R package **bayesm**; 338 weeks × 7 brands) | 91 KB | Yes |
| 05 | Amazon product reviews (Kaggle; 1,597 reviews × 27 columns) | 17.9 MB | No (place it at `05-brand-review-text-mining/data/Amazon_Reviews_dataset_Kaggle.csv`) |

## Setup

```bash
git clone https://github.com/DhanushRamachandran/marketing-analytics-basket-conjoint-pricing.git
cd marketing-analytics-basket-conjoint-pricing
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m nltk.downloader stopwords   # needed for assignment 05
jupyter notebook
```

Notebooks read data through paths relative to their own folder (`data/...`). Launch Jupyter from the repository root and open the notebook inside its folder.

## Tech Stack

Python · pandas · NumPy · statsmodels · scikit-learn · mlxtend · PyMC / ArviZ · NLTK · WordCloud · Matplotlib / Seaborn · Jupyter

## Acknowledgements

- **Marketing Analytics**, MS in Applied Data Science, The University of Chicago.
- Datasets: R packages `conjoint` and `bayesm` (Dominick's Finer Foods data, courtesy of the University of Chicago Booth School of Business), and Kaggle contributors.
