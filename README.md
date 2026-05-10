# Diabetes ML

A small machine learning project that uses a Jupyter notebook to predict diabetes outcomes from clinical input features. The current workflow loads `diabetes.csv`, preprocesses the data with `StandardScaler`, trains a K-Nearest Neighbors classifier, and evaluates the model with accuracy and a confusion matrix.

## Project Contents

- `diabetes_ML.ipynb` - main notebook containing the full workflow
- `diabetes.csv` - dataset used for training and evaluation
- `requirements.txt` - Python dependencies for the project

## Dataset

The dataset contains 768 rows and 9 columns:

- Features: `Pregnancies`, `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`, `DiabetesPedigreeFunction`, `Age`
- Target: `Outcome`

## Current Workflow

1. Import required libraries
2. Load the dataset with pandas
3. Split features and target labels
4. Create training and test sets
5. Scale the input features with `StandardScaler`
6. Train a `KNeighborsClassifier` with `n_neighbors=3`
7. Evaluate predictions using accuracy and a confusion matrix

The notebook output currently shows an accuracy of about `70.78%` on the test split.

## Setup

1. Create and activate a virtual environment
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start Jupyter:

```bash
jupyter notebook
```

4. Open `diabetes_ML.ipynb` and run the cells in order

## Notes

- The project is notebook-based and does not yet include a standalone Python training script
- `diabetes.csv` is intentionally kept in the repository because the notebook depends on it directly
