# Titanic dataset exploration

Beginner data-exploration project: the classic Titanic passenger dataset loaded into pandas, inspected, and summarised with two exported charts plus a correlation heatmap.

## Files

| File | What it is |
|---|---|
| `titanic_exploration.ipynb` | The main notebook; run it top to bottom |
| `titanic.csv` | The dataset (891 passengers), so the notebook runs offline |
| `chart_survival_by_class.png` | Bar chart: survival rate per passenger class |
| `chart_age_distribution.png` | Histogram of passenger ages |
| `chart_correlation_heatmap.png` | Stretch goal: correlation heatmap of numeric columns |

## Key results

- 891 passengers, 15 columns, overall survival rate **38.4%**.
- Missing values: `deck` 688 (77.2%), `age` 177 (19.9%), `embarked`/`embark_town` 2.
- Survival by class: **First 63.0%**, Second 47.3%, Third **24.2%**.
- Survival by sex: **women 74.2%**, men **18.9%**.
- Combined effect: first-class women **96.8%** vs third-class men **13.5%**.
- Median passenger age **28 years**; the age histogram peaks in the late teens/early twenties.

## Run it

Locally (Python 3.11 with `pip install pandas numpy matplotlib seaborn jupyter`):

```
jupyter notebook titanic_exploration.ipynb
```

Without `titanic.csv` next to the notebook, the first code cell falls back to
`seaborn.load_dataset("titanic")`, which needs internet access.

In Colab/Kaggle: upload the notebook (and optionally `titanic.csv`), then
Runtime → Run all / Run All.

## How this notebook is structured

1. Load and inspect (`.head()`, `.info()`, `.describe()`)
2. Missing values (`.isnull().sum()`)
3. Survival by class and sex (`.groupby()`, `pivot_table`)
4. Charts with titles and axis labels, exported as PNGs
5. Stretch goal: `sns.heatmap(df.corr())` style correlation heatmap
