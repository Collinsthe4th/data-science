# Data Science

This repository holds my data science work: university assignments, personal projects, code and notes. Data science is the practice of using maths, statistics, programming and knowledge of a field to find insights in large amounts of data and to make predictions from it.

The projects from my [data portfolio](https://app.notion.com/p/COLLINS-AKAGHA-2d0ad92d5d4c8068a982f25f973895cb) each live in their own repository, so that every project has its own code, tests and README. I linked all of them here in the `projects/` folder (as Git submodules, which means each folder points to the project's own repository). This page is the index.

## Projects

### Forecasting and prediction

| Project | What I did | Key result | Repository |
|---|---|---|---|
| Walmart Sales Forecast | Forecast weekly sales for 3,331 store and department pairs across 45 stores, with features that are known 39 weeks ahead | 11.6% lower error (WMAE) than the "same week last year" rule | [walmart-sales-forecast](https://github.com/Collinsthe4th/walmart-sales-forecast) |
| Telco Customer Churn | Predicted which of 7,043 telecom customers will cancel, and worked out who should receive a retention offer | ROC-AUC of 0.845, and the top 10% of scored customers churned at 2.86 times the average rate | [telco-customer-churn](https://github.com/Collinsthe4th/telco-customer-churn) |
| Cancer Patient Prediction | Built a screening model from a 15-question lung cancer survey of 276 people, tested with 50 rounds of cross-validation | ROC-AUC of 0.940 for a logistic regression | [cancer-patient-prediction](https://github.com/Collinsthe4th/cancer-patient-prediction) |
| House Price Predictor | Chose a house price model for 489 Boston neighbourhoods with nested cross-validation, and served it as a web app with a price range | R² of 0.836 for a random forest | [boston-housing-prediction](https://github.com/Collinsthe4th/boston-housing-prediction) |

Table 1- Forecasting and prediction projects.

### Experiments and marketing analysis

| Project | What I did | Key result | Repository |
|---|---|---|---|
| A/B Testing for a New Web Feature | Tested a redesigned landing page against the current one with 100 users and four hypothesis tests | Conversion rose from 42% to 66% (p = 0.008) | [ab-testing-web-feature](https://github.com/Collinsthe4th/ab-testing-web-feature) |
| Marketing Analysis for a New Product Launch | Tested which planning choices move sell-through across 2,133 luxury cosmetics pop-up events | Event format was the only real lever (+4.7 points), and launches could not be predicted from pre-launch data | [product-launch-marketing-analysis](https://github.com/Collinsthe4th/product-launch-marketing-analysis) |

Table 2- Experiment and marketing projects.

### Recommender systems and NLP

| Project | What I did | Key result | Repository |
|---|---|---|---|
| Anime Recommendation System | Built a content-based recommender from synopses (TF-IDF, a way of weighting words by how rare they are) and shared genres, packaged so other apps can install it | Finds a sequel or spin-off in the top 10 for 96.9% of titles that have one | [anime-recommendation-system](https://github.com/Collinsthe4th/anime-recommendation-system) |
| AnimRec (Django) | Put the same anime model behind a Django web app with a JSON API | 11 tests, including production settings checks | [animrec-django](https://github.com/Collinsthe4th/animrec-django) |
| Netflix Movie and Series Recommender | Built a recommender over 8,809 Netflix titles and served it with Flask and Streamlit | With director tags hidden, it still finds the same director's other work in the top 10 for 43.7% of titles | [netflix-recommender](https://github.com/Collinsthe4th/netflix-recommender) |

Table 3- Recommender system projects.

### In progress

The following projects are on my portfolio but do not have a repository yet. I will link them here when they are done.

1. Energy Consumption Analysis
2. Healthcare Data Analysis
3. A/B Testing and Conversion Rate Optimisation
4. End-to-End Relational Database Implementation

## How the projects are built

Every project repository follows the same structure, so they are easy to compare and run.

1. `src/` holds the code as a small Python package with docstrings and type hints.
2. `scripts/` holds the steps that train, evaluate or analyse, and they write their numbers to `results/metrics.json`.
3. `tests/` holds unit tests, which GitHub Actions runs on every push.
4. `streamlit_app.py` is an interactive app for the project (all except the Django app). Each README explains how to run it.

All the numbers in the tables above come from those `results/metrics.json` files, so they can be checked by running the scripts again.

## Getting the projects

To download this repository together with every project in it:

```bash
git clone --recurse-submodules https://github.com/Collinsthe4th/data-science.git
```

To update the project folders later to the newest version of each repository:

```bash
git submodule update --remote
```

Each project can also be cloned on its own from its link in the tables.

## Contact

You can email me at collinsakagha22@gmail.com or reach me on LinkedIn. I am open to full-time roles and short contract work in data analysis, machine learning and business intelligence.
