# Car Price Prediction Project

## Project Overview

This project implements a **machine learning solution for predicting car prices** using Linear Regression. The model analyzes various car characteristics including design specifications, engine features, and performance metrics to estimate vehicle prices in USD.

## Dataset

The project uses the `CarPrice_dataset.csv` dataset containing:
- **205 car samples** with 26 features each
- **23 predictive features** describing car attributes:
  - 14 numeric features: `symboling`, `wheelbase`, `carlength`, `carwidth`, `carheight`, `curbweight`, `enginesize`, `boreratio`, `stroke`, `compressionratio`, `horsepower`, `peakrpm`, `citympg`, `highwaympg`
  - 9 categorical features: `fueltype`, `aspiration`, `doornumber`, `carbody`, `drivewheel`, `enginelocation`, `enginetype`, `cylindernumber`, `fuelsystem`
- Target variable: `price` (USD)

## Methodology

### Data Preprocessing
- Removed identifier columns (`car_ID`, `CarName`) to prevent data leakage
- Split dataset: 80% training, 20% testing (random_state=42)
- Implemented a preprocessing pipeline:
  - **Numeric features**: StandardScaler for normalization
  - **Categorical features**: OneHotEncoder with `handle_unknown="ignore"`

### Model Architecture
- **Algorithm**: Linear Regression
- **Pipeline**: Integrated preprocessing and modeling using sklearn's `Pipeline` and `ColumnTransformer`
- **Evaluation Metrics**: RMSE (Root Mean Squared Error) and R² Score

## Results

### Model Performance
- **Test RMSE**: 3,172.90 USD
- **Test R² Score**: 0.872 (87.2% of price variance explained)
- **Cross-Validation** (5-fold): Mean R² = 0.277 ± 0.434

The model demonstrates strong predictive performance on the test set, with the high R² score indicating that the linear relationships captured explain most of the price variation. The cross-validation results reflect the small dataset size and high variability across different data splits.

## Data Analysis & Visualizations

The project includes comprehensive exploratory data analysis with visualizations:

1. **Price Distribution**: Histogram and boxplot revealing right-skewed distribution with outliers above $30,000
2. **Correlation Heatmap**: Identifies strong positive correlations between price and features like `enginesize`, `curbweight`, and `horsepower`
3. **Feature Analysis**: Regression plots for key features showing linear relationships with price
4. **Car Body Analysis**: Bar chart comparing average prices across different car body types (convertible, sedan, hatchback, etc.)
5. **Prediction Accuracy**: Scatter plot of actual vs. predicted prices demonstrating model fit quality

## Key Insights

- **Engine size, curb weight, and horsepower** are the strongest predictors of car price (positive correlation)
- **Fuel economy** (`citympg`, `highwaympg`) shows a negative correlation with price
- **Car body type** significantly influences pricing, with convertibles and hardtops generally priced higher than wagons and hatchbacks

## Technology Stack

- **Python** with core libraries:
  - pandas, numpy for data manipulation
  - scikit-learn for machine learning pipeline
  - matplotlib, seaborn for data visualization

## Files Structure

- `notebook.ipynb`: Main Jupyter notebook with complete analysis and model implementation
- `CarPrice_dataset.csv`: Dataset file
- `report.md`: Detailed project report (in Vietnamese)

## Future Improvements

- Experiment with regularized models (Ridge, Lasso, ElasticNet) to reduce variance
- Add feature engineering (interaction terms, feature transformations)
- Implement feature selection techniques
- Try more complex models (Random Forest, Gradient Boosting) for non-linear relationships
- Handle outliers more robustly for improved generalization

## Usage

To run this project:
1. Ensure required Python packages are installed (pandas, numpy, scikit-learn, matplotlib, seaborn)
2. Update the `DATA_PATH` in the notebook to point to your dataset location
3. Execute all cells in `notebook.ipynb`

---

**Course**: MAI391 - Machine Learning  
**Institution**: FPT University

