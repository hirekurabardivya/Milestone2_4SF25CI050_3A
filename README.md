# Milestone2_4SF25CI050_3A

Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Jupyter Notebook
- 
 Dataset
The project uses the `fraudTrain.csv` dataset.

The dataset contains **1,296,675 transactions** and 23 columns.

The target column is:
- `is_fraud = 0` – Legitimate transaction
- `is_fraud = 1` – Fraudulent transaction

1. Data Loading and Understanding
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Checked dataset shape, columns, and data types.
- Examined statistical summaries.

2. Data Cleaning
- Checked missing values.
- Checked duplicate records.
- Examined transaction amounts.
- Checked negative and zero transaction amounts.

3. Exploratory Data Analysis (EDA)
Performed data visualization to understand transaction patterns:
- Fraud vs legitimate transactions.
- Fraud distribution using pie charts.
- Fraud by transaction category.
- Average transaction amount by fraud status.
- Monthly fraud transaction trends.
- Transaction amount vs city population.
- Correlation heatmap.
- Fraud transactions by gender.

4. Outlier Detection and Handling
- Calculated minimum, maximum, Q1, Q3, and median.
- Used the Interquartile Range (IQR) method.
- Identified outliers.
- Applied outlier capping using the `clip()` function.
- Compared original and capped transaction amounts.

5. Handling Imbalanced Data
The dataset contains significantly more legitimate transactions than fraudulent transactions.

Applied three techniques:
- Upsampling
- Downsampling
- SMOTE (Synthetic Minority Over-sampling Technique)

6. Data Preprocessing
- Selected numerical features.
- Separated input features (X) and target variable (y).
- Split the dataset into training and testing sets.
- Applied StandardScaler.
- Used SMOTE on the training data to balance the classes.

Results and Observations
- The dataset contains a highly imbalanced fraud distribution.
- Fraudulent transactions have a higher average transaction amount.
- The IQR method identified 67,290 outliers.
- Upsampling and downsampling helped balance the class distribution.
- SMOTE successfully balanced the training data.
