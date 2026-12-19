# Indian Packaged Foods Classification Using Decision Tree

## Project Overview

This project focuses on building a Machine Learning classification model using the **Decision Tree Classifier** to predict the category of packaged food products based on their nutritional composition and other product characteristics.

The dataset contains information about 852 packaged food products marketed in India, including product details, serving sizes, nutritional values, ingredients, and price-related information.

The objective is to develop a model that can automatically classify a packaged food product into its appropriate food category using the available product attributes.

## Problem Statement

A food analytics company wants to automatically classify packaged food products based on their nutritional composition.

The goal is to build a Decision Tree Classification model that predicts the main food category using features such as serving size, calories, carbohydrates, proteins, and other relevant nutritional characteristics.

## Dataset Description

**Dataset:** Indian Packaged Foods Nutritional Composition Dataset (2026)

The dataset contains information about 852 packaged food products marketed in India.

Some of the important columns include:

| Column | Description |
|---|---|
| `S.No` | Unique serial number assigned to each product record |
| `Item name` | Name of the packaged food product |
| `Brand_Name` | Brand or manufacturer name |
| `Category` | Main food category (Target Variable) |
| `Sub_Category` | More specific classification within the main food category |
| `Ingredients` | List of ingredients used in the product |
| `Serving_Size_g` | Standard serving size in grams |
| `Calories_kcal` | Total calories provided by the serving |
| `Carbohydrates_g` | Carbohydrate content in grams |
| `Proteins_g` | Protein content in grams |

The dataset also contains additional nutritional and price-related attributes, which are explored and documented during data analysis.

## Machine Learning Approach

**Algorithm:** Decision Tree Classifier

**Type:** Supervised Machine Learning – Classification

- **Input (X):** Relevant nutritional values and product characteristics.
- **Output (y):** `Category` of the packaged food product.

The Decision Tree algorithm learns decision rules from the training data and uses them to predict the food category of unseen products.

## Project Workflow

1. **Dataset Understanding**
   - Load and inspect the dataset.
   - Understand the features, data types, and target variable.
   - Review the column descriptions.

2. **Exploratory Data Analysis (EDA)**
   - Perform statistical analysis.
   - Analyse the distribution of food categories.
   - Study relationships between nutritional values and food categories.
   - Identify potential outliers and patterns.

3. **Data Cleaning and Preprocessing**
   - Check and handle missing values.
   - Identify and handle duplicate records.
   - Perform necessary data type conversions.
   - Encode categorical variables into numerical representations.
   - Select relevant features for model building.

4. **Train-Test Split**
   - Separate independent variables (X) and the dependent variable (y).
   - Split the dataset into training and testing datasets.

5. **Model Building**
   - Implement the Decision Tree Classifier using Scikit-learn.
   - Train the model using the training dataset.

6. **Model Evaluation**
   - Evaluate the model using classification metrics.
   - Analyse the confusion matrix.
   - Visualize and interpret the Decision Tree.

7. **Prediction on New Data**
   - Use the trained model to predict the category of a new packaged food product.

## New Product Prediction

The assignment requires predicting the food category of the following new product:

| Feature | Input Value |
|---|---|
| Item name | High Protein Snack |
| Brand_Name | Sample Brand |
| Serving_Size_g | 50 |
| Calories_kcal | 220 |
| Carbohydrates_g | 25 |
| Proteins_g | 12 |

Any additional nutritional features required by the selected model are handled appropriately, and the approach is explained in the notebook.

## Model Evaluation Metrics

The Decision Tree Classifier is evaluated using the following metrics:

- **Accuracy:** Measures the overall proportion of correct predictions.
- **Precision:** Measures how many predicted positive classifications are actually correct.
- **Recall:** Measures how many actual positive classifications are correctly identified.
- **F1 Score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Shows the distribution of correct and incorrect predictions across food categories.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion

This project demonstrates the application of a Decision Tree Classification algorithm to classify Indian packaged food products based on their nutritional composition and product characteristics.

Through dataset exploration, preprocessing, visualization, model training, and evaluation, the project provides practical experience in applying supervised Machine Learning techniques to a real-world food classification problem.

The final prediction demonstrates how the trained model can be used to classify a new packaged food product based on its available attributes.

