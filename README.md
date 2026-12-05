# Survival Prediction Using Machine Learning

## About the Project
This is one of my initial hands-on Machine Learning projects, developed as part of my college coursework.

The project uses a Random Forest Classifier to predict patient survival outcomes based on clinical, demographic, medical history, and vital sign information.

The target variable is `hospital_death`, which indicates whether a patient survived or deceased.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Machine Learning Algorithm
- Random Forest Classifier

## Project Workflow
1. Load and explore the patient dataset.
2. Select relevant features and target variable.
3. Split the dataset into training and testing sets.
4. Train the Random Forest classification model.
5. Generate predictions on test data.
6. Evaluate the model using accuracy, precision, recall, F1-score, and confusion matrix.
7. Experiment with a classification probability threshold.

## Dataset
Source: [Kaggle – Patient Dataset](https://www.kaggle.com/datasets/mitishaagarwal/patient)

## Results
- Initial model accuracy: approximately 92%.
- Evaluated using a confusion matrix and classification report.
- Also experimented with adjusting the classification threshold to improve the detection of deceased patients.

**Note:** The dataset is imbalanced, so accuracy alone does not represent the model's ability to identify deceased patients. The recall for this class is considerably lower.

## Purpose
This project helped me understand the fundamentals of Machine Learning, supervised learning, classification algorithms, model training, and performance evaluation.

## Disclaimer
This project is for educational purposes only and is not intended for real-world medical decision-making.
