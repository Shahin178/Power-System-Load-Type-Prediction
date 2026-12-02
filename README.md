# Power System Load Type Prediction

A machine-learning classification project that predicts the power-system `Load_Type` from historical electricity-consumption measurements.

## Objective

Classify each observation into one of three categories:

- `Light_Load`
- `Medium_Load`
- `Maximum_Load`

The workflow covers data preprocessing, exploratory data analysis (EDA), feature engineering, chronological validation, model comparison, and final model evaluation.

## Dataset

The notebook expects the source CSV at:

```text
data/load_data.csv
```

The dataset used in the analysis contains 2018 observations recorded at 15-minute intervals and includes these fields:

| Column | Description |
|---|---|
| `Date_Time` | Timestamp of the observation |
| `Usage_kWh` | Industry energy consumption in kWh |
| `Lagging_Current_Reactive.Power_kVarh` | Lagging reactive power in kVarh |
| `Leading_Current_Reactive_Power_kVarh` | Leading reactive power in kVarh |
| `CO2(tCO2)` | CO₂-related measurement as supplied in the dataset |
| `NSM` | Number of seconds from midnight |
| `Load_Type` | Target class: Light, Medium, or Maximum load |

The notebook also inspects two power-factor columns. These are excluded from the modelling features after values above 100 were identified during data-quality checks. The original dataframe is retained while a cleaned working copy is used for modelling.

**Dataset note:** The CSV itself is not included in this package. Add the dataset you were provided as `data/load_data.csv` before running the notebook. Do not upload private or restricted data to a public repository.

## Methodology

1. Inspect the dataset, data types, missing values, duplicate timestamps, and target distribution.
2. Parse `Date_Time`, remove duplicate timestamps, and recalculate `NSM` from the timestamp.
3. Create `Hour`, `Day`, `Month`, and `DayOfWeek` features.
4. Split chronologically:
   - Training: January–October 2018
   - Validation: November 2018
   - Final test: December 2018
5. Compare Logistic Regression, Random Forest, and Extra Trees using November validation data.
6. Select Random Forest based on the highest validation macro F1-score.
7. Refit the selected model using January–November data and evaluate on December.

Numeric missing values are handled using median imputation inside scikit-learn pipelines. The Random Forest model uses `class_weight="balanced"`.

## Results

### Validation results (November 2018)

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 60.45% | 54.54% |
| Random Forest | 68.13% | 59.40% |
| Extra Trees | 68.06% | 59.31% |

Random Forest was selected because it achieved the highest validation macro F1-score.

### Final test results (December 2018)

| Metric | Score |
|---|---:|
| Accuracy | **94.12%** |
| Macro F1-score | **93.68%** |

Class-wise test F1-scores:

| Load type | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Light_Load | 0.99 | 0.91 | 0.95 |
| Maximum_Load | 0.86 | 0.99 | 0.93 |
| Medium_Load | 0.89 | 0.98 | 0.94 |

The final test set contains 2,976 observations. The reported metrics are from the notebook's held-out December evaluation.

## Project Structure

```text
power_system_load_type_prediction/
├── data/
│   └── load_data.csv                 # Add the provided dataset here
├── power_system_load_type_prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

After running the final notebook cell, the trained model is saved as:

```text
load_type_prediction_model.pkl
```

The model file is generated locally and is ignored by Git by default.

## Setup and Execution

### 1. Create and activate a virtual environment (recommended)

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

Place the provided CSV at `data/load_data.csv`.

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `power_system_load_type_prediction.ipynb` and run all cells from top to bottom.

## Requirements

Python 3.9 or newer is recommended. The package dependencies and version ranges are listed in `requirements.txt`.

## Important Interpretation

This notebook classifies the load type associated with each recorded observation using measurements from that observation and time-derived features. It is **not a future-load forecasting system**: forecasting would require shifting the target to a future timestamp and ensuring that only information available before that timestamp is used.

## Author

Add your name and contact or GitHub profile here before submitting, if required by your institution.
