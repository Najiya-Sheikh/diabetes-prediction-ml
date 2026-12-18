# diabetes-prediction-ml
A Machine Learning project that predicts diabetes using Logistic Regression, featuring data preprocessing, feature engineering, hyperparameter tuning, and model evaluation.
# Diabetes Prediction Using Logistic Regression

A Machine Learning project that predicts the likelihood of diabetes based on patient information, symptoms, and health-related attributes using Logistic Regression.

## Project Overview

This project implements a supervised machine learning classification model to predict whether a person is likely to have diabetes based on input features such as age, gender, and various symptoms.

The model is trained using a labeled dataset and evaluated on unseen test data to measure its performance.

## Features

- Data loading and preprocessing using Pandas.
- Numerical feature scaling using StandardScaler.
- Categorical feature encoding using OneHotEncoder.
- Logistic Regression classification.
- Hyperparameter optimization using GridSearchCV.
- Repeated Stratified 5-Fold Cross-Validation.
- Model evaluation using accuracy, precision, recall, and F1-score.
- Confusion matrix visualization.
- ROC curve and ROC-AUC evaluation.
- Interactive prediction using user-provided inputs.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Machine Learning Workflow

1. **Data Loading:** Load the training and testing datasets using Pandas.
2. **Preprocessing:** Separate numerical and categorical features.
3. **Feature Transformation:** Apply StandardScaler and OneHotEncoder.
4. **Model Training:** Train a Logistic Regression classifier.
5. **Hyperparameter Tuning:** Use GridSearchCV with Repeated Stratified K-Fold Cross-Validation.
6. **Evaluation:** Evaluate the trained model using unseen test data.
7. **Prediction:** Accept user inputs and predict the classification with class probabilities.

## Model Performance

The model was evaluated on a separate test dataset containing 40 samples.

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 87.50% |
| Precision | 92.59% |
| Recall | 89.29% |
| F1-Score | 90.91% |
| ROC-AUC | 0.946 |

**Best Model Parameters:**
- C: 0.1
- Penalty: L2
- Solver: lbfgs
- Class Weight: None

## Project Structure

```text
diabetes-prediction-ml/
│
├── Diabetes_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/diabetes-prediction-ml.git
   ```

2. Navigate to the project directory:

   ```bash
   cd diabetes-prediction-ml
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Upload the required training and testing CSV files when prompted.

6. Run the notebook cells sequentially to train, evaluate, and test the model.

## Dataset

The project uses separate training and testing CSV files.

- Training dataset: 160 samples.
- Testing dataset: 40 samples.
- Target column: `class`.
- Classification labels: `Positive` and `Negative`.

The dataset files are not included in this repository. Add the appropriate dataset source and attribution here before publishing.

## Disclaimer

This project is developed for educational and machine learning experimentation purposes only. Its predictions are not medical diagnoses and should not be used as a substitute for professional medical advice or clinical testing.

## Author

**Najiya Sheikh**

GitHub: https://github.com/YOUR-USERNAME

