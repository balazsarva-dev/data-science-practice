# Data Science Practice

Jupyter notebooks from my data science learning path (Codecademy and self-study, 2023–2024): exploratory data analysis, statistical testing and supervised machine learning in Python.

**Stack:** pandas, NumPy, matplotlib, seaborn, SciPy, statsmodels, scikit-learn, mlxtend, Surprise

## Structure

### `eda/` – Exploratory data analysis

| Project | What it covers |
|---|---|
| `diabetes` | Inspecting, cleaning and validating diagnostic data of women patients |
| `nba` | Associations between teams, win rates and playoff appearances |
| `page_visits_funnel` | Joining visit, cart, checkout and purchase tables to measure funnel drop-off |
| `census` | Cleaning and recasting census variables with pandas |
| `medical_insurance` | Group project: what drives US medical insurance costs |
| `hurricane` | Processing hurricane records with plain Python data structures |
| `stack_overflow` | Analysis of the Stack Overflow developer survey* |
| `jeopardy` | Filtering and aggregating Jeopardy! questions* |
| `airline` | ~130,000 flights: how coach and first-class prices relate to each other, to night and weekend flights |
| `mushroom` | Comparing mushroom species through their attributes, with clear visualisations |

\* The raw CSVs (35–50 MB) are not included; download them from the Codecademy project pages.

### `statistics/` – Hypothesis testing and distributions

| Project | What it covers |
|---|---|
| `binom_test.ipynb` | Binomial test |
| `contingency_chi2_practice.ipynb` | Contingency tables, chi-square test |
| `product_defects` | Poisson distribution of daily product defects |
| `Practice_Projects/Familiar` | t-test and chi-square on subscriber lifespans |
| `Practice_Projects/Farmburg` | A/B test analysis with a binomial test |
| `Practice_Projects/FetchMaker` | ANOVA and Tukey's range test on dog data |
| `Practice_Projects/Heart` | Heart disease data (UCI): two-sample tests |
| `Practice_Projects/States_2015` | US states 2015 data exploration |
| `Practice_Projects/Data_featuring` | Feature engineering on review data |

### `machine_learning/` – Supervised learning and recommenders

| Project | What it covers |
|---|---|
| `LinearRegression/Tennis` | Predicting tennis player earnings from match stats |
| `LinearRegression/Multi_linear` | Multiple linear regression |
| `LogisticRegression/Breast_cancer` | Breast cancer classification, ROC curve and threshold tuning |
| `LogisticRegression/Fraudulent` | Fraudulent transaction detection |
| `KNearest/NetFlix` | K-nearest neighbours on the TMDB 5000 movie dataset |
| `Decision_tree` | Decision tree classifiers |
| `Obesity` | Feature selection with wrapper methods (sequential, RFE) |
| `Wine_quality` | Wine quality prediction |
| `housing` | California housing price regression |
| `soccer` | Premier League (2022/23, 2023/24) match outcome prediction |
| `Recommender_system` | Movie recommender with the Surprise library |
| `Others` | Supervised regression/classification overview, UCI ML repo practice, math helpers |

## Running the notebooks

```bash
python -m venv .venv && source .venv/bin/activate
pip install jupyter pandas numpy matplotlib seaborn scipy statsmodels scikit-learn mlxtend scikit-surprise ucimlrepo
jupyter lab
```

Each notebook reads its CSV from its own folder.
