# iPhone Reviews: Data Cleaning, Sentiment Analysis & EDA

An end-to-end Python project cleaning, analyzing, and visualizing Amazon India customer reviews using **Pandas**, **TextBlob**, **Matplotlib**, and **Seaborn**.

> **Data Note:** Although the raw dataset filename is `apple_iphone_11_reviews.csv`, all records inside correspond to the **Apple iPhone XR (64GB) - Black** on Amazon India.

---

## Project Overview
1. **Data Cleaning & Preprocessing**
   - Standardized whitespace and restored missing values across text columns.
   - Dropped the redundant `index` column.
   - Parsed text-based `helpful_count` entries (e.g., `"One person found this helpful"`, `"5,087 people..."`) into integers.
   - Extracted numeric star ratings from strings (e.g., `"5.0 out of 5 stars"` → `5.0`) and converted `reviewed_at` to `datetime`.
   - Removed **23 duplicate reviews** (ignoring page-specific `url` differences) and dropped **2 completely empty reviews** (both title and text missing).
   - Engineered helper columns: `review_year`, `review_month`, `year_month`, and `review_text_length`.
   - Cleaned output: **4,985 reviews** with **0 missing values** (down from 5,010 raw rows).

2. **Sentiment Analysis & Custom Rating**
   - Combined `review_title` and `review_text` into `full_text` for full context.
   - Scored each review's polarity (`-1.0` to `+1.0`) using **TextBlob**.
   - Classified reviews into **Positive** (`≥ 0.05`), **Neutral**, and **Negative** (`≤ -0.05`).
   - Mapped polarity scores to a custom 1–5 sentiment-derived rating (`new_rating`) to compare against Amazon's original star ratings.

3. **Exploratory Data Analysis & Visualizations**
   - Correlation heatmap of numerical features
   - Distribution of original star ratings vs. sentiment labels
   - Crosstab heatmap of Star Rating vs. Sentiment counts
   - Dual-axis monthly review volume & average rating trend

---

## Key Findings
- **Overall Sentiment:** **84.81%** Positive (4,228), **9.01%** Neutral (449), and **6.18%** Negative (308).
- **Average Rating:** **4.49 / 5.0** across 4,985 reviews (spanning November 2018 – April 2020).
- **Engagement Correlation:** `helpful_count` and `total_comments` are strongly correlated (`r = 0.865`).
- **Rating vs. Sentiment:** Original star ratings correlate moderately with TextBlob polarity (`r = 0.558`).
- **Review Length:** Longer reviews tend to lean slightly more critical (weak negative correlation with rating `r = -0.174` and sentiment `r = -0.267`).
- **Seasonal Spike:** Review volume surged sharply in **October–November 2019** while monthly average ratings stayed steady around 4.3–4.7 stars.

---

## Project Structure
```text
iphone-review-sentiment-analysis/
├── data/
│   └── apple_iphone_11_reviews.csv
├── images/
│   ├── correlation_heatmap.png
│   ├── rating_vs_sentiment_heatmap.png
│   ├── rating_sentiment_dist.png
│   └── monthly_trend.png
├── analysis.ipynb
├── requirements.txt
└── README.md
