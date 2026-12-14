# Student Performance Data Analysis

A beginner-friendly Python project that explores and preprocesses student performance data. The dataset is created directly in the script and includes study hours, attendance, department, and marks.

## Features

- Creates a sample dataset using pandas
- Displays the dataset and summary statistics
- Checks for missing values and duplicate rows
- Demonstrates filling a missing attendance value with the median
- Converts department categories into numeric columns
- Separates the features from the target marks
- Splits the data into training and test sets
- Scales the numeric features using `StandardScaler`

## Dataset columns

- `Study_Hours`: hours spent studying
- `Attendance`: attendance percentage
- `Department`: student's department
- `Marks`: exam marks

## Requirements

- Python 3
- pandas
- scikit-learn

Install the required packages:

```bash
pip install pandas scikit-learn
```

## Run the project

```bash
python student_dataset.py
```

The script prints the dataset, data summaries, missing-value and duplicate checks, encoded feature columns, and training and test set sizes.

## Note

This script demonstrates data inspection and preprocessing. It does not currently train a prediction model or calculate evaluation metrics.
