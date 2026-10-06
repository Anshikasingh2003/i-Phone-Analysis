# iPhone Sales Analysis on Flipkart

**Tools:** Python (pandas, NumPy, Plotly), Jupyter Notebook

An analysis of iPhone listings on Flipkart India to understand which models customers rate highest and how price and discounts relate to customer engagement.

## Business questions

1. Which are the top 10 highest-rated iPhones on Flipkart?
2. How many ratings and reviews do the highest-rated iPhones have?
3. How does sale price relate to the number of ratings?
4. How does discount percentage relate to the number of ratings?
5. Which iPhone is the most and least expensive?

## Data

`apple_products.csv`: 62 iPhone listings scraped from Flipkart.
Columns: Product Name, Product URL, Brand, Sale Price, MRP, Discount Percentage, Number Of Ratings, Number Of Reviews, UPC, Star Rating, RAM.

## Approach

1. Loaded the data with pandas and checked for missing values (none found) and summary statistics.
2. Sorted by star rating to find the top 10 highest-rated models.
3. Built Plotly bar charts of ratings and reviews for those models.
4. Built Plotly scatter plots with OLS trendlines to compare sale price and discount against the number of ratings.
5. Found the most and least expensive listings.

## Key results

| Metric | Value |
| --- | --- |
| Listings analysed | 62 |
| Price range | ₹29,999 – ₹1,40,900 |
| Average star rating | 4.58 |
| Listings with a discount | 48 of 62 (up to 29% off) |
| Most expensive | iPhone 12 Pro (512 GB) – ₹1,40,900 |
| Least expensive | iPhone SE (64 GB) – ₹29,999 |

## Charts

![Ratings of the top 10 highest-rated iPhones](images/ratings_top10.png)

![Reviews of the top 10 highest-rated iPhones](images/reviews_top10.png)

![Sale price vs number of ratings](images/price_vs_ratings.png)

![Discount percentage vs number of ratings](images/discount_vs_ratings.png)

## Insights

- **iPhone 11 Pro Max models are the highest rated** at 4.7 stars.
- **Cheaper iPhones get far more ratings.** Sale price and number of ratings have a strong negative correlation (−0.70): the iPhone SE has about 96,000 ratings, while most models above ₹1 lakh have between about 500 and 7,000.
- **Discounts go with engagement.** Discount percentage and number of ratings have a positive correlation (0.68), so discounted models attract more buyers who leave ratings.
- Ratings are consistently high across all models (4.5 to 4.7), so price and discount, not quality perception, separate the popular models.

## Files

- `Project i phone Data sales Analysis.ipynb` – full analysis
- `apple_products.csv` – data
- `images/` – charts exported from the notebook
