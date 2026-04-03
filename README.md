# Understanding ML Workflow - Iris Dataset

A practitioner-focused, educational project for learning **classification** with the Iris dataset using **scikit-learn**.

## Overview

This project walks through the end-to-end machine learning workflow for a basic classification task. The goal is to build the habit of thinking like a practitioner, not just make the code run.

## What You Will Learn

1. Understanding the problem
2. Inspecting and exploring a dataset
3. Visualizing feature distributions
4. Splitting data into training and test sets
5. Training a baseline classifier (Decision Tree)
6. Making predictions
7. Evaluating results honestly (classification report, confusion matrix)

## Project Structure

```
datascience/
├── understanding_ml_workflow_iris_dataset.ipynb   # Main notebook
├── requirements.txt                                # Python dependencies
└── README.md
```

## Requirements

- Python 3.8+
- pandas
- matplotlib
- scikit-learn

Install dependencies:

```bash
pip install -r requirements.txt
```

## Getting Started

```bash
jupyter notebook understanding_ml_workflow_iris_dataset.ipynb
```

## Dataset

The [Iris dataset](https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html) is a classic benchmark dataset with:

- **150 samples**
- **4 numeric features** (sepal length, sepal width, petal length, petal width)
- **3 target classes** (setosa, versicolor, virginica)
- **No missing values**

Its simplicity makes it ideal for learning workflow fundamentals without getting distracted by data cleaning.

## Author

Olatunde Adedeji
