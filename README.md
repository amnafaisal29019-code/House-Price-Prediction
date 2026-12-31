
# House Price Prediction Using Machine Learning

## Table of Contents
1. Overview
2. Project Objectives
3. Features
4. Dataset
5. Machine Learning Algorithms
6. Data Preprocessing
7. Feature Selection
8. Model Evaluation
9. Technologies Used
10. Project Structure
11. System Workflow
12. Flowchart
13. Model Explanation
14. Code
15. Output
16. Installation
17. How to Run
18. Future Improvements
19. Author

## 1. Overview

House Price Prediction is a Machine Learning project that predicts house prices based on property features. The system uses housing data to train machine learning models and estimate house prices in Pakistani Rupees (PKR).

## 2. Project Objectives

- Predict house prices using Machine Learning.
- Understand housing data.
- Apply regression algorithms.
- Compare model performance.
- Identify the best-performing model.

## 3. Features

- House price prediction.
- Dataset analysis.
- Data preprocessing.
- Machine Learning model training.
- Model evaluation.
- Graphical representation of results.

## 4. Dataset

The dataset contains house-related information used to train and test the models.

- Total records: 1500 (if confirmed in the dataset).
- Input features: Property details.
- Target variable: House Price.

The dataset includes property information such as area, bedrooms, bathrooms, location and other relevant features.

## 5. Machine Learning Algorithms

The project uses regression algorithms to predict house prices.

Algorithms used should match the actual project notebook.

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- K-Nearest Neighbors Regressor

## 6. Data Preprocessing

Data preprocessing prepares the dataset before model training.

Steps include:

- Checking missing values.
- Removing duplicate records.
- Handling categorical data.
- Preparing input and target variables.
- Splitting data into training and testing sets.

## 7. Feature Selection

Feature selection identifies the important property features that help predict house prices.

Examples include:

- Area
- Bedrooms
- Bathrooms
- Location
- House age

## 8. Model Evaluation

The models are evaluated using the following metrics:

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted prices.

**Root Mean Squared Error (RMSE)**

Measures prediction error and gives more weight to larger errors.

**R2 Score**

Shows how well the model explains variations in house prices. A higher R2 score generally indicates better performance.

## 9. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- GitHub

## 10. Project Structure

House-Price-Prediction/

- README.md
- House_Price_Prediction_Project.ipynb
- house_price_prediction_1500_rows(1).csv
- Results and Graphs

## 11. System Workflow

1. Start the project.
2. Load the housing dataset.
3. Explore the dataset.
4. Preprocess the data.
5. Select input features and target variable.
6. Split the dataset into training and testing sets.
7. Train Machine Learning models.
8. Predict house prices.
9. Evaluate model performance.
10. Display results and graphs.

## 12. Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[/Load House Price Dataset/]
    B --> C[Explore Dataset]
    C --> D{Are Missing Values Present?}
    D -->|Yes| E[Handle Missing Values]
    D -->|No| F[Continue Processing]
    E --> F
    F --> G[Data Preprocessing]
    G --> H[Feature Selection]
    H --> I[Split Training and Testing Data]
    I --> J[Train Machine Learning Models]
    J --> K[/Predict House Prices/]
    K --> L[Evaluate Model Performance]
    L --> M{Is Model Performance Satisfactory?}
    M -->|No| J
    M -->|Yes| N[/Display Prediction Results and Graphs/]
    N --> O([End])
```

### Flowchart Symbols Explanation

- **Oval:** Start and End.
- **Parallelogram:** Input and Output.
- **Rectangle:** Processing steps.
- **Diamond:** Decision making.
- **Arrows:** Direction of workflow.

## 13. Model Explanation

Machine Learning models learn patterns from the training dataset.

The input features describe the property, while the target variable represents its actual price.

After training, the model uses testing data to predict house prices. Predicted prices are compared with actual prices to evaluate performance.

## 14. Code

The complete Python implementation is available in the project notebook.

Main code steps:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.read_csv("house_price_prediction_1500_rows(1).csv")

print(df.head())

print(df.info())

print(df.isnull().sum())
```

The remaining preprocessing, model training, prediction and evaluation code is included in the project notebook.

## 15. Output

The project produces:

- Predicted house prices.
- Model evaluation results.
- MAE values.
- RMSE values.
- R2 scores.
- Graphs comparing model performance.

Actual output values and screenshots can be viewed in the project notebook.

## 16. Installation

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib scikit-learn
```

## 17. How to Run

1. Open Google Colab.
2. Open the project notebook.
3. Upload the dataset.
4. Run all code cells.
5. View the predicted prices.
6. Check evaluation metrics and graphs.

## 18. Future Improvements

- Use a larger dataset.
- Improve prediction accuracy.
- Add more property features.
- Develop a simple web application.
- Improve the user interface.

## 19. Author

**Name:** Amna Faisal

**Project:** House Price Prediction Using Machine Learning

**Platform:** Google Colab and GitHub

