# House Prices Prediction (Regression)

Predicting house sale prices on the Kaggle "House Prices: Advanced Regression Techniques" dataset, using Python, pandas and scikit-learn.

## Goal
Predict `SalePrice` from the characteristics of a house.

## Dataset
- 1,460 houses and 81 columns.
- `SalePrice` is right-skewed: most houses are mid-priced, a few are very expensive.
- Some columns have many missing values. In columns like `Alley`, a missing value means the house has no alley.

## Approach
1. Explored the data: missing values and the distribution of `SalePrice`.
2. Chose numeric features by their correlation with `SalePrice`.
3. Split the data 80/20 into train and test sets.
4. Trained a Linear Regression model and evaluated it with R².
5. Tried training on log(`SalePrice`) to reduce the effect of very expensive houses.

## Results (R² on the test set)
| Setup | R² |
|---|---|
| 3 features (OverallQual, GrLivArea, GarageCars) | 0.75 |
| 6 features (+ TotalBsmtSF, YearBuilt, FullBath) | 0.79 |
| 6 features + log-transformed price | 0.80 |

The log-price model scored 0.83 on the log scale, but 0.80 when predictions are converted back to real prices. The table uses the real-price scale so the numbers are comparable.

## Limitations
- Numeric features only, no categorical columns such as `Neighborhood` yet.
- One train/test split, so results vary slightly with a different split.

## Next steps
- Add categorical features.
- Try Random Forest and cross-validation.
- Tune hyperparameters.

## How to run
1. `pip install pandas numpy matplotlib scikit-learn jupyter`
2. Download `train.csv` from the Kaggle competition page and put it in the same folder as the notebook (rename it if your notebook reads a different file name).
3. Open `house_prices.ipynb` in Jupyter and run all cells.
