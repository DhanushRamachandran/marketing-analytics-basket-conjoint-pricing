# 05 · Brand Delighters & Disappointers from Product Reviews

## Objective
Test whether online product reviews can produce **brand maps** and lists of **delighters and disappointers**, using TF-IDF, word clouds, LDA topic modelling and document clustering.

## Data
- **Main dataset (not versioned, 17.9 MB):** Amazon product reviews from Kaggle (`Amazon_Reviews_dataset_Kaggle.csv`, 1,597 reviews × 27 columns, including `brand`, `name`, `reviews.rating`, `reviews.title`, `reviews.text`). Place it at `data/Amazon_Reviews_dataset_Kaggle.csv`.
- `data/amazon_reviews_sample.csv` and `data/cleaned_amazon_reviews.csv`: a small 10-review synthetic sample used in the GenAI comparison section.

## Approach
1. **Pre-processing.** Lowercasing and removal of punctuation, numbers, and NLTK plus custom stop words.
2. **TF-IDF matrices** for review text (1,597 × 7,472) and review titles (1,597 × 1,078).
3. **Word clouds** per brand, for titles and for text.
4. **LDA topic modelling.** The number of topics is chosen by perplexity (k = 2 to 10), and topic-to-brand association is checked.
5. **K-Means clustering** of documents (k = 2 to 5), visualized with PCA.
6. **Critical assessment** of sampling bias and of whether the outputs can support brand maps or brand-health claims.
7. **GenAI comparison.** The pipeline is repeated with naive prompts and with expert prompts.

## Results
- The data is heavily imbalanced: **Amazon 1,585 reviews vs. Moshi 12**.
- Review titles are overwhelmingly positive ("love", "great", "best"), while review text adds concerns about specific devices.
- LDA perplexity is lowest at **k = 2** (633.5 on the full-text matrix). The topics split into a *Prime / Fire TV streaming* theme and a *Kindle / Echo device experience* theme. Topics are only partly brand-specific: 86.9% of Amazon reviews and 100% of Moshi reviews fall in the same dominant topic.
- **Conclusion:** review mining cannot give a reliable brand map or delighter/disappointer list here. The reasons are self-selection bias (the J-shaped review distribution), incentivized reviews, brand imbalance, and the fact that LDA finds themes rather than sentiment or positioning. Attribute ratings with factor analysis or sentiment-aware models would be needed.
- `figures/brand_map_pca.png` comes from the GenAI section and is built on the 10-review synthetic sample. It is shown only to illustrate the method.

| | |
|---|---|
| ![Amazon titles](figures/wordcloud_amazon_titles.png) | ![LDA perplexity](figures/lda_perplexity.png) |

## How to run
1. Place the Kaggle CSV in `data/`.
2. Run `python -m nltk.downloader stopwords`.
3. Open and run `brand_review_text_mining.ipynb` from this folder.
