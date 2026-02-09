# Long COVID Treatment Hypothesis Discovery

This project implements a Python-based pipeline for extracting, structuring, and analyzing patient-reported long COVID treatments from unstructured Reddit posts. The goal was to identify and rank interventions associated with symptom improvement using real-world evidence, in a context where no established treatments currently exist.

### Methods
- Collected ~800 public posts from a long COVID-focused subreddit using the Reddit API (PRAW)
- Cleaned and structured data using pandas, storing post text and metadata in tabular form
- Used the ChatGPT API for structured extraction of treatment mentions and symptoms after rule-based methods proved insufficient due to linguistic variability
- Normalized extracted treatments via custom synonym mapping, deduplication, and categorization into intervention domains (e.g. supplements, exercise, diet, mind–body therapies)

### Analysis
- Computed descriptive statistics (treatment frequencies, symptom-level distributions) using pandas and scipy
- Ranked treatments by prevalence and symptom-specific association with reported improvement
- Generated exploratory visualizations (ranked bar plots, outcome summaries) using matplotlib

### Notes
This project focuses on exploratory hypothesis generation from patient-reported data. Raw data and implementation code are not publicly released due to ethical considerations and API constraints.
