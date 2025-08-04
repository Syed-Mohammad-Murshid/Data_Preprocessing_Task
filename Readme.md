# Task 1: Data Preprocessing - Titanic Dataset

## ✅ Objective
To clean and preprocess the Titanic dataset for Machine Learning models.

## ✅ Steps Performed
1. Loaded the Titanic dataset using Pandas.
2. Checked dataset information and missing values.
3. Handled missing values:
   - Filled Age with median.
   - Filled Embarked with mode.
   - Dropped Cabin column (too many missing values).
4. Encoded categorical variables (Sex, Embarked) using One-Hot Encoding.
5. Dropped unnecessary columns: Name, Ticket, PassengerId.
6. Scaled numerical features (Age, Fare) using StandardScaler.
7. Removed outliers from Age and Fare using IQR method.
8. Visualized data with boxplots after outlier removal.
9. Saved the cleaned dataset as `cleaned_titanic.csv`.

## ✅ Final Dataset
- Shape: ~705 rows and 9 columns
- Columns: Survived, Pclass, Age, SibSp, Parch, Fare, Sex_male, Embarked_Q, Embarked_S

## ✅ Tools Used
- Python, Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn

## ✅ How to Run
- Open the notebook in Google Colab or Jupyter.
- Run all the cells in order.
- The cleaned dataset will be saved as `cleaned_titanic.csv`.
