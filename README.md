# Marketing Analytics: Market Basket, Conjoint and Pricing

> Applied marketing science in Python: customer segmentation, market basket analysis, conjoint analysis with market simulation, price-elasticity competitive mapping, text-mined brand perception, and ad click and conversion prediction. Assignments 01 to 05 were also re-run with Generative AI tools to judge where data-science judgment adds value.

Coursework from the **Marketing Analytics** course in the MS in Applied Data Science program at **The University of Chicago** (Winter 2026). Each folder is self-contained, with a notebook, its data (or instructions to obtain it), result figures and a short README.

---

## Assignments

| # | Topic | Business question | Techniques | Key result |
|---|---|---|---|---|
| 01 | [Boat market segmentation](01-boat-market-segmentation/) | Which customer segments exist among boat owners? | PCA, K-Modes clustering, train/test validation, persona profiling | Five segments from 2,813 survey responses, with similar sizes in train and test |
| 02 | [Market basket analysis](02-market-basket-analysis/) | Which products are bought together, and which bundles should be promoted? | One-hot baskets, Apriori, FP-Growth, support / confidence / lift | 358 frequent itemsets (min support 2%); strongest rule lift = 19.35 (Regency teacup sets) |
| 03 | [Conjoint analysis](03-conjoint-analysis/) | Which chocolate attributes drive preference, and what share would new concepts win? | Effects-coded OLS part-worths, aggregate OLS, linear mixed model, Bayesian hierarchical model (PyMC), K-Means benefit segments, logit share simulator | *Kind* explains 81% of attribute importance; individual and aggregate models tie on holdout MSE (0.50) |
| 04 | [Price-elasticity competitive map](04-price-elasticity-competitive-map/) | How price-sensitive is each canned-tuna brand, and where does each brand sit competitively? | Log-log demand models, year/month fixed effects, HC3 robust SEs, cross-price GLS, market-share models | Own-price elasticities from -3.89 to -6.08; client pricing-strategy report |
| 05 | [Brand review text mining](05-brand-review-text-mining/) | Can online reviews produce brand maps and delighters/disappointers lists? | Text cleaning, TF-IDF, word clouds, LDA topic models (perplexity), K-Means + PCA | LDA perplexity lowest at k = 2; concluded that review data alone cannot give a reliable brand map |
| 06 | [Ad click and conversion prediction](06-ad-click-conversion-prediction/) | Which ads get clicks, and which lead to sales? | Logistic Regression, Random Forest, Gradient Boosting (12 models), feature importance | Units-sold model: ROC-AUC 0.911; content category, ad network and media cost drive sales |

Assignments 01 to 05 include a **"Data Science vs. GenAI"** comparison: the task is solved (1) by hand, (2) with GenAI guided by data-science prompts, and (3) with GenAI and naive prompts. The outcomes are compared to show where expert judgment was needed, for example support thresholds, effects coding, identifiability and sampling bias.

## Repository Structure

```
marketing-analytics-basket-conjoint-pricing/
├── README.md
├── requirements.txt
├── .gitignore
├── 01-boat-market-segmentation/
│   ├── README.md
│   ├── boat_market_segmentation.ipynb
│   ├── data/README.md                     # survey description (dataset not versioned)
│   └── figures/                           # elbow, segment sizes, correlations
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
├── 05-brand-review-text-mining/
│   ├── README.md
│   ├── brand_review_text_mining.ipynb
│   ├── data/                              # small samples; full Kaggle file not versioned
│   └── figures/                           # word clouds, LDA perplexity, brand map
└── 06-ad-click-conversion-prediction/
    ├── README.md
    ├── ad_click_conversion_prediction.ipynb
    ├── data/README.md                     # dataset description (files not versioned)
    └── figures/feature_importance.png
```

## Data

| Assignment | Dataset | Size | Included? |
|---|---|---|---|
| 01 | Boat owner survey (course case material) | 2,813 responses | No, see [`01-boat-market-segmentation/data/README.md`](01-boat-market-segmentation/data/README.md) |
| 02 | Online retail transactions (Kaggle *Market Basket Analysis*) | 522,064 rows · 7 columns | No, see [`02-market-basket-analysis/data/README.md`](02-market-basket-analysis/data/README.md) |
| 03 | `chocolate` data from the R package **conjoint** (16 profiles × 5 attributes) | < 1 KB | Yes |
| 04 | Dominick's canned tuna weekly scanner data (`tuna` from the R package **bayesm**; 338 weeks × 7 brands) | 91 KB | Yes |
| 05 | Amazon product reviews (Kaggle; 1,597 reviews × 27 columns) | 17.9 MB | No (place it at `05-brand-review-text-mining/data/Amazon_Reviews_dataset_Kaggle.csv`) |
| 06 | Social media advertising and digital retail media | 300,000 and 19,735 rows | No, see [`06-ad-click-conversion-prediction/data/README.md`](06-ad-click-conversion-prediction/data/README.md) |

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

Python · pandas · NumPy · statsmodels · scikit-learn · kmodes · mlxtend · PyMC / ArviZ · NLTK · WordCloud · Matplotlib / Seaborn · Jupyter

## Acknowledgements

- **Marketing Analytics**, MS in Applied Data Science, The University of Chicago.
- Datasets: R packages `conjoint` and `bayesm` (Dominick's Finer Foods data, courtesy of the University of Chicago Booth School of Business), and Kaggle contributors.
