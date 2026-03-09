# Machine Learning: Psychological State Classification

> **Academic Note**: This project was completed as part of the M.Sc. Cognitive Science curriculum (Course: Machine Learning) with ajrajn. It comprises two core assignments: CART (Decision Trees) and Random Forest Ensemble learning.

## Project Overview
This repository explores predictive modeling of human psychological states using a dedicated behavioral dataset (`psychological_state_dataset.csv`). The project implements and compares two tree-based algorithms to identify key behavioral predictors and maximize classification accuracy.

## Methodology
The analysis follows a standardized data science workflow across both implementations:
1.  **Data Loading & Exploratory Analysis**: Handling subject-specific psychological metrics via `pandas`.
2.  **Preprocessing**: Splitting the dataset into training and testing sets to ensure unbiased evaluation.
3.  **Model Implementation**:
    * **CART (Classification and Regression Trees)**: A single-tree approach using the `DecisionTreeClassifier` to create interpretable decision rules.
    * **Random Forest**: An ensemble method using `RandomForestClassifier` to reduce variance and improve predictive stability through multiple decision trees.
4.  **Feature Importance Analysis**: Identifying which psychological or behavioral variables most significantly impact the model's predictions.

## Technical Implementation
* **Language**: Python
* **Key Libraries**: `scikit-learn`, `pandas`, `matplotlib`.
* **Visualizations**: 
    * Generation of decision tree diagrams using `plot_tree` to visualize the logic flow of the CART model.
    * Feature importance bar charts to rank key indicators of psychological states.

## Evaluation Metrics
Models are evaluated based on:
* **Accuracy Score**: Overall correctness of the state classification.
* **Confusion Matrix**: Analyzing specific misclassification patterns (e.g., distinguishing between different psychological levels).
* **Classification Report**: Detailed Breakdown of Precision, Recall, and F1-Score.

## How to Use
1. Ensure `psychological_state_dataset.csv` is uploaded to the runtime environment.
2. Execute `ML_Assgn_CART.ipynb` for an interpretable, single-tree model.
3. Execute `ML_Random_Forest.ipynb` for the high-performance ensemble approach.
