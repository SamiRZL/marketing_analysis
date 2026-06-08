# Marketing Analytics Project

## Project Overview

This repository contains a marketing analytics project focused on customer behavior, product engagement, and sentiment analysis of customer reviews. The work is structured around SQL data preparation, a Python sentiment analysis notebook, and visualization/report assets.

## Contents

- `data/`
  - Contains database backup files and raw data sources used for analysis.
- `sql/queries/`
  - SQL scripts for building and cleaning fact and dimension tables.
  - Includes customer reviews, engagement data, customer journeys, customer demographics, and product dimensions.
- `notebooks/`
  - `sentiment_analysis_script.ipynb`: Python notebook that extracts review text from SQL, applies VADER sentiment scoring, categorizes sentiment, and exports enriched review data.
- `dashboards/`
  - `dashboard_marketing_analysis.pbix`: Power BI dashboard file for visualizing key marketing metrics.
- `reports/`
  - Presentation files summarizing the business problem, analysis findings, and recommended actions.

## Key Analyses

### Sentiment Analysis
- Uses NLTK VADER to calculate sentiment scores for customer reviews.
- Combines sentiment score with review ratings to produce a categorical sentiment label.
- Buckets sentiment scores into range categories for downstream reporting.
- Exports the enriched dataset to `fact_customer_reviews_with_sentiment.csv`.

### SQL Data Preparation
- `fact_customer_reviews.sql`: extracts and cleans review records from `customer_reviews`.
- `fact_engagement_data.sql`: normalizes engagement records and separates views/clicks data.
- `fact_customer_journey.sql`: deduplicates journey rows and fills missing duration with averaged values.
- `dim_products.sql`: enriches product records with price categories.
- `dim_customers.sql`: joins customer profiles with geography data for location-based analysis.

## Setup and Usage

1. Install Python dependencies:

```bash
pip install pandas nltk pyodbc sqlalchemy
```

2. Ensure access to the SQL Server database and update the connection string in `notebooks/sentiment_analysis_script.ipynb` if needed.

3. Run the sentiment notebook to generate the enriched review output.

4. Open `dashboards/dashboard_marketing_analysis.pbix` in Power BI for interactive visualization.

## Notes

- The notebook expects a SQL Server instance with the `PortfolioProject_MarketingAnalytics` database.
- The SQL scripts should be executed against the same database schema.
- The `reports/` folder contains presentation materials for stakeholders.

## Contact

For questions about this project or help reproducing the analysis, review the notebook and SQL scripts in this repository.