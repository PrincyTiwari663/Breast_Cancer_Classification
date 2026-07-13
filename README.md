Project Title: Breast Cancer Classification using Logistic Regression Model

Project Overview:This project uses Logistic Regression, a supervised machine learning algorithm, to classify breast tumors as Malignant (Cancerous) or Benign (Non-Cancerous) based on medical diagnostic features.
The project includes data preprocessing, exploratory data analysis (EDA), model training, evaluation, and model saving using joblib.

Dataset: Breast Cancer Wisconsin (Diagnostic)
Source: Kaggle
Target Variable: diagnosis
  - M = Malignant
  - B = Benign

Technologies Used:
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

Workflow:
1. Load the dataset
2. Perform Exploratory Data Analysis (EDA)
3. Clean and preprocess the data
4. Encode the target variable
5. Split the dataset into training and testing sets
6. Scale the features using `StandardScaler`
7. Train a Logistic Regression model
8. Evaluate the model
9. Save the trained model and scaler
    

Model Performance:
Metric | Score |
Accuracy | **97%** |
Precision (Benign) | 0.99 |
Recall (Benign) | 0.96 |
F1-score (Benign) | 0.98 |
Precision (Malignant) | 0.94 |
Recall (Malignant) | 0.98 |
F1-score (Malignant) | 0.96 |

The model achieved 97% accuracy, demonstrating strong performance in distinguishing between benign and malignant tumors.

Future Improvements:
- Hyperparameter tuning
- Cross-validation
- Streamlit web application
- Compare Logistic Regression with other classification algorithms

