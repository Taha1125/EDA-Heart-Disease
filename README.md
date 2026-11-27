# Heart Disease Prediction — EDA, Data Cleaning & Feature Selection

Exploratory Data Analysis (EDA), data preprocessing, and statistical feature extraction on the Heart Disease dataset (`heart.csv`) containing **918 patient records** and **12 clinical features**.

## Dataset Overview
- **Rows & Columns:** 918 records, 12 features (`0` duplicates, `0` null values).
- **Target Variable:** `HeartDisease` (`1` = Heart Disease, `0` = Normal).
- **Features:** `Age`, `Sex`, `ChestPainType`, `RestingBP`, `Cholesterol`, `FastingBS`, `RestingECG`, `MaxHR`, `ExerciseAngina`, `Oldpeak`, `ST_Slope`.

## Workflow

1. **Data Inspection & Cleaning**
   - Checked dataset shape, data types, and confirmed no missing or duplicate rows.
   - Replaced physiologically invalid `0` values in `Cholesterol` (172 entries) and `RestingBP` with their respective non-zero means (`244.64` and `132.40`).

2. **Exploratory Data Analysis (EDA)**
   - Visualized target class balance (`HeartDisease` distribution).
   - Plotted histograms with KDE curves for `Age`, `RestingBP`, `Cholesterol`, and `MaxHR`.
   - Checked `Cholesterol` outliers using boxplots and analyzed `ChestPainType` against `HeartDisease`.

3. **Feature Extraction & Statistical Testing**
   - **Pearson Correlation (`pearsonr`):** Measured linear correlation and statistical significance ($p$-values) between continuous numerical features (`Age`, `RestingBP`, `Cholesterol`, `MaxHR`, `Oldpeak`) and `HeartDisease`.
   - **Chi-Square Test of Independence (`chi2_contingency`):** Evaluated associations between categorical features (`Sex`, `ChestPainType`, `FastingBS`, `RestingECG`, `ExerciseAngina`, `ST_Slope`) and `HeartDisease` to retain the most predictive features.

## Tech Stack
- Python, NumPy, Pandas, Matplotlib, Seaborn, SciPy (`scipy.stats`)

## How to Run
```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
jupyter notebook
