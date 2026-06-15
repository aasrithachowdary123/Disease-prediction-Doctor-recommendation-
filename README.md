# Disease Prediction and Doctor Recommendation System

## Overview

The Disease Prediction and Doctor Recommendation System is a Machine Learning-based healthcare application that predicts diseases based on user-provided symptoms and recommends the appropriate medical specialist for consultation. The system utilizes symptom-disease relationships from a healthcare dataset and applies the XGBoost classification algorithm to achieve accurate disease predictions.

## Features

* Predicts diseases from a set of symptoms.
* Recommends suitable medical specialists based on the predicted disease.
* Uses XGBoost for multi-class disease classification.
* Supports multiple disease categories and specialist mappings.
* Provides high prediction accuracy with efficient performance.
* Includes model evaluation using confusion matrix and classification metrics.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib
* Seaborn

## Dataset

The project uses a symptom-disease dataset containing various symptoms as input features and corresponding diseases as target labels.

### Dataset Files

* `Training_data.csv`
* `Testing.csv`

Each symptom is represented as a binary feature indicating its presence or absence, while the target variable represents the diagnosed disease.

## Machine Learning Workflow

### 1. Data Collection

Training and testing datasets are loaded and analyzed.

### 2. Data Preprocessing

* Missing and inconsistent values are handled.
* Disease labels are encoded using LabelEncoder.
* Features and target variables are separated.

### 3. Model Training

The XGBoost Classifier is trained on symptom-based features to learn disease patterns.

### 4. Disease Prediction

The trained model predicts diseases based on selected symptoms.

### 5. Doctor Recommendation

A specialist recommendation system maps predicted diseases to the most relevant healthcare professionals.

### 6. Model Evaluation

The model performance is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

## Project Structure

```text
Disease-Prediction-System/
│
├── Training_data.csv
├── Testing.csv
├── disease_prediction.ipynb
├── requirements.txt
└── README.md
```

## Model Performance

### XGBoost Classification Accuracy

```text
Accuracy: 98.52%
```

### Final Disease Prediction Model Accuracy

```text
Accuracy: 98.07%
```

### Evaluation Metrics

* Precision: ~98%
* Recall: ~98%
* F1-Score: ~98%

The confusion matrix and classification report indicate strong classification performance across multiple disease categories.

## Sample Predictions

### Example 1

**Symptoms:**

```text
itching, skin_rash, nodal_skin_eruptions
```

**Prediction:**

```text
Disease: Fungal Infection
Specialist: Dermatologist
```

### Example 2

**Symptoms:**

```text
joint_pain, stiff_neck, weakness_in_limbs
```

**Prediction:**

```text
Disease: Cervical Spondylosis
Specialist: Orthopedic Specialist
```

### Example 3

**Symptoms:**

```text
fatigue, weight_loss, excessive_hunger
```

**Prediction:**

```text
Disease: Diabetes
Specialist: Endocrinologist
```

## Doctor Recommendation Module

The system recommends specialists such as:

* Dermatologist
* Allergist / Immunologist
* Gastroenterologist
* Hepatologist
* Endocrinologist
* Pulmonologist
* Cardiologist
* Neurologist
* Orthopedic Specialist
* Rheumatologist
* Urologist
* Infectious Disease Specialist
* Hematologist
* Vascular Surgeon
* General Physician

## Future Enhancements

* Natural language symptom input support.
* Top-k disease prediction with confidence scores.
* Integration with hospital and doctor databases.
* Web application deployment using Flask or Streamlit.
* Real-time healthcare assistance and appointment recommendations.

## Conclusion

The Disease Prediction and Doctor Recommendation System successfully applies Machine Learning techniques to predict diseases from symptoms and recommend suitable medical specialists. Using the XGBoost algorithm, the system achieved over 98% prediction accuracy, demonstrating strong classification performance and reliability. The project highlights the practical application of Machine Learning in healthcare by assisting users in obtaining preliminary disease insights and appropriate specialist recommendations.
