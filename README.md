# Titanic Exploratory Data Analysis (EDA)

A beginner-friendly Data Analyst portfolio project analyzing the classic Titanic dataset (**891 passenger records**) using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset Information

- **Source**: Built-in `titanic` dataset via Seaborn (`sns.load_dataset("titanic")`), containing 891 rows and 15 columns (`survived`, `pclass`, `sex`, `age`, `sibsp`, `parch`, `fare`, `embarked`, `class`, `who`, `adult_male`, `deck`, `embark_town`, `alive`, `alone`).
- **Raw Data Preservation**: Loaded into `raw_df` and copied to `df` so the original dataset is never modified.

## Methodology

1. **Data Exploration**: Inspected `head()`, `tail()`, `shape`, `info()`, and `describe()`.
2. **Missing Value Handling**:
   - `age`: Imputed with the **median** (`28.0`).
   - `embarked` and `embark_town`: Imputed with the **mode** (`S` / `Southampton`).
   - `deck`: **Not imputed** because >77% of values are missing.
3. **Duplicate Investigation**: Preserved all **891 records** because identical-looking rows can represent different passengers (no `PassengerId` column).
4. **Grouping & Aggregation**: Analyzed survival by `sex`, `pclass`, and `age_group`.
5. **Visualizations**: 5 charts + 1 correlation heatmap.
6. **Business Insights & Conclusion**: Summarized 3 key numerical findings while noting association vs. causation.

## How to View & Run the Notebook

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `titanic_eda.ipynb` in Jupyter Notebook or VS Code:
   ```bash
   jupyter notebook titanic_eda.ipynb
   ```
