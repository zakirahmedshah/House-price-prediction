# Project 1: House Price Prediction

Algorithm: Linear Regression
Dataset: house_prices.csv (included, 60 rows: sqft, bedrooms, bathrooms, age, price)

## Files
- house_price_prediction.py — main script
- house_prices.csv — dataset

## Setup in VS Code

1. Create a project folder and place both files inside it.
2. Open the folder in VS Code (File > Open Folder).
3. Open a terminal in VS Code (Terminal > New Terminal).
4. Install required libraries:
   pip install pandas scikit-learn matplotlib
5. Run the script:
   python house_price_prediction.py

## What the script does
1. Loads the dataset.
2. Selects sqft, bedrooms, bathrooms, age as inputs and price as the target.
3. Splits data into training (80%) and testing (20%) sets.
4. Trains a Linear Regression model.
5. Evaluates it using Mean Squared Error and R2 Score.
6. Predicts the price of one new sample house.
7. Shows a scatter plot comparing actual vs predicted prices.

## Next step
Once this runs successfully, tell me and I will give you Project 2: Diabetes Prediction.
