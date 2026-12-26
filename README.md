# Titanic Survival Prediction

A classification project that predicts whether a Titanic passenger survived, comparing a Decision Tree with a Random Forest.

## Dataset

`train.csv` has 891 passengers and 12 columns. The target is `Survived` (0 = no, 1 = yes), and 38.4% of passengers survived.

## Workflow

1. **Exploration:** checked data types, summary statistics and missing values.
2. **Missing values:** filled `Age` with the median and `Embarked` with the most common value.
3. **Visualisation:** plotted survival counts, survival by gender and passenger class, and age distribution.
4. **Features:** used `Pclass`, `Age`, `SibSp`, `Parch`, `Fare` and `Embarked`, with `Age` and `Embarked` one-hot encoded.
5. **Modelling:** used an 80/20 stratified split to train a Decision Tree (`max_depth=5`) and a Random Forest (100 trees).

## Results

| Model | Test accuracy |
|---|---|
| Decision Tree | 62.0% |
| Random Forest | 63.1% |
| Baseline: predict that no one survived | 61.5% |

The Decision Tree's ROC-AUC is 0.66. `Fare` was the most important feature in the Random Forest.

## Limitations and Next Steps

- `Sex` is not used as a model feature, although it was explored in the charts.
- `Age` is one-hot encoded, which creates many sparse columns. It should stay numeric.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to Run

1. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
2. Upload `train.csv` to `/content/` in Google Colab, or change the file path.
3. Run all cells in order.
