# Fertilizer Yield Prediction (Simple Linear Regression)

A Simple Linear Regression notebook modeling the relationship between nitrogen fertilizer input and potato yield (`Fertilizers.csv`).

## Overview

- **Input Feature:** `Nitrogen_Fertilizer`
- **Target Variable:** `Potato_Yield_tonnes_per_acre`
- **Evaluation:** MAE, MSE, and $R^2$ score with regression line visualization

## Regression Fit

![Fertilizer vs Potato Yield](screenshots/regression_plot.png)

## Project Structure

```text
fertilizer-yield-prediction/
├── Fertilizer.ipynb
├── Fertilizers.csv
├── screenshots/
│   └── regression_plot.png
├── requirements.txt
└── README.md
```

## Running Locally

```bash
git clone https://github.com/WardaAhad/fertilizer-yield-prediction.git
cd fertilizer-yield-prediction
pip install -r requirements.txt
jupyter notebook Fertilizer.ipynb
```
