# Housingprice
1. ** Import Libraries**  
   The script begins by importing essential Python libraries for data handling (`pandas`, `numpy`), visualization (`matplotlib`, `seaborn`), and machine learning (`scikit-learn`).

2. ** Load and Prepare the Dataset**  
   - The California housing dataset is loaded using `fetch_california_housing()`.
   - A DataFrame `df` is created with feature columns and a new column `'PRICE'` representing the target variable (median house value).
   - The shape and first few rows of the dataset are printed for inspection.

3. ** Visualize the Data**  
   - A histogram shows the distribution of house prices.
   - A heatmap displays the correlation between features and the target price.

4. ** Split Features and Target**  
   - `x`: All feature columns.
   - `y`: The target column `'PRICE'`.
   - The data is split into training and testing sets (80% train, 20% test).

5. ** Standardize the Features**  
   - A `StandardScaler` is used to normalize the feature values.
   - Both training and testing data are scaled to improve model performance.

6. ** Train a Linear Regression Model**  
   - A `LinearRegression` model is trained on the scaled training data.

7. ** Make Predictions and Evaluate**  
   - Predictions are made on the test set.
   - Evaluation metrics are calculated:
     - **Mean Squared Error (MSE)**
     - **Root Mean Squared Error (RMSE)**
     - **R² Score** (explained variance)

8.  Compare Actual vs Predicted Prices  
   - A DataFrame compares actual house prices with predicted values.
   - A scatter plot visualizes the relationship between actual and predicted prices.


