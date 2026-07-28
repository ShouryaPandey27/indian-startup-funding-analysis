# Indian Startup Funding Analysis

A data cleaning and exploratory analysis project examining Indian startup funding trends between 2015 and 2019, built with Python and Pandas.

## About This Project

This project takes a real-world, messy dataset of Indian startup funding deals and turns it into a set of clear, well-reasoned findings about how startup funding behaved over time — which sectors and cities attracted the most money, how investment stages compare, and which investors were most active. A significant part of the project involved diagnosing and fixing real data-quality issues: encoding artifacts, inconsistent city/industry naming, malformed dates, and multi-value cells — each handled with a deliberate, explainable decision rather than a blind fix.

## Dataset

- **Source:** [Indian Startup Funding dataset, Kaggle](https://www.kaggle.com/datasets/sudalairajkumar/indian-startup-funding)
- **Size:** 3044 rows, 10 columns (before cleaning)
- **Fields:** Startup name, industry vertical, subvertical, city location, investors, investment type, funding amount, and date

## Questions Answered

1. How has total startup funding in India changed year over year?
2. Which industries received the most total funding overall?
3. Which cities are rising vs. declining as startup hubs over time?
4. What are the most common investment round types, and how does funding amount vary by round type?
5. Who are the most active investors, and do they concentrate in specific sectors or cities?

## Key Findings

- **Funding grew sharply into 2017, dipped in 2018, and rebounded in 2019** — 2020 data was excluded from this comparison since the dataset only covers up to January 13, 2020.
- **E-Commerce leads all industries in total funding**, but only once several spelling variants (eCommerce, ECommerce, E-Commerce) were merged — before cleaning, Consumer Internet incorrectly appeared to lead.
- **Bengaluru dominates funding but is highly volatile** (boom–bust–boom pattern), while **New Delhi shows a genuine decline** and **Noida shows a sharp rise** in 2019.
- **Median funding climbs consistently with investment stage** (Seed → Series A → B → C → D), matching real-world expectations.
- **Most top investors (Sequoia Capital, Accel Partners, Blume Ventures, SAIF Partners) concentrate heavily in Consumer Internet and Bengaluru**, with Kalaari Capital (Technology-focused) and Indian Angel Network (New Delhi-focused) as notable exceptions.

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Data Cleaning Highlights

- Fixed encoding artifacts (including inconsistent, variable-length backslash sequences) across multiple text columns
- Consolidated dozens of duplicate category labels (industry names, city names, investment round types) using mapping dictionaries
- Converted currency text to numeric values using `pd.to_numeric(errors='coerce')` to safely handle undisclosed/malformed amounts
- Parsed inconsistent date formats explicitly to avoid day/month ambiguity
- Split and exploded multi-investor cells to enable accurate per-investor analysis