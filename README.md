# PR. 2 Data Cleanser

# Patient Health Data Cleaning Project

## Project Overview
This project uses Python and Jupyter Notebook to clean a patient health dataset. It focuses on handling missing values, detecting and treating outliers, and preparing a final cleaned dataset for further analysis.

## Project File
- `10818_PR_2.ipynb` — Jupyter Notebook containing the data-cleaning workflow.

## Dataset
The notebook loads `Patient_Health_3000.csv`. The CSV file is not included in this project file, so place it in the location expected by the notebook or update the path in the dataset-import cell.

Expected columns used in the notebook include:
- `age`
- `bmi`
- `blood_pressure`
- `cholesterol`
- `glucose`
- `region`
- `gender`

## Technologies and Libraries
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- scikit-learn

## Project Workflow

### Part A: Handling Missing Values
1. Identify missing values and calculate their percentages.
2. Apply numerical imputation strategies such as mean, median, and mode.
3. Fill missing categorical values using the most frequent value.
4. Apply K-Nearest Neighbours (KNN) imputation.
5. Set up an Iterative Imputer (MICE-style) approach.

### Part B: Handling Outliers
1. Detect potential outliers using the Z-score method.
2. Detect potential outliers using the IQR method.
3. Identify potential outliers using percentile limits.
4. Apply Winsorization/capping to limit extreme values.
5. Compare summaries before and after outlier treatment.

### Part C: Final Clean Dataset and Reporting
1. Create and inspect the final cleaned dataset.
2. Check remaining missing values and duplicate records.
3. Summarize the dataset.
4. Compare imputation strategies.
5. Discuss which outlier-handling approach preserves data quality.
6. Explain how data cleaning improves dataset usability.

## Installation

Install the required packages:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

## How to Run
1. Download or clone the project files.
2. Keep `Patient_Health_3000.csv` available locally.
3. Open `10818_PR_2.ipynb` in Jupyter Notebook or JupyterLab.
4. Update the CSV path in the **Import the Dataset** section if necessary.
5. Run the notebook cells in order, from top to bottom.

## Notes
- The notebook currently contains a Windows-specific dataset path. Change it to the location of your CSV file before running.
- Imputation and outlier treatment should be reviewed in context before using the cleaned data for medical or clinical decisions.
- The notebook is an educational data-cleaning exercise and is not a medical diagnostic tool.

## Author
Tushar Bagle
