# Heart_diseases_prediction

# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

Heart Disease Prediction is a Machine Learning-based web application that predicts the potential risk of heart disease based on user-provided medical parameters.

The project uses a **Logistic Regression classification model** to analyze input features and generate a prediction. A user-friendly interface is developed using **Streamlit**, allowing users to enter health-related information and view prediction results.

The application provides an estimated risk category: Low Risk or High Risk.

## 🎯 Objectives

- To develop a Machine Learning model for heart disease risk prediction.
- To understand and apply data preprocessing and feature scaling techniques.
- To implement Logistic Regression for binary classification.
- To build an interactive web application using Streamlit.
- To integrate a trained ML model into a user-friendly application.

## 🛠️ Technologies Used

Programming Language = Python
Data manupilation = pandas
Numerical operation = Numpy
Machine Learning = Scikit-learn
Classification Algorithm = Logistic Regression
Feature scaling = StandardScaler
Model serialization = Joblib
Web application = Streamlit

## 🧠 Machine Learning Model

**Algorithm: Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

In this project, it is used to classify the provided health parameters into two categories:

- **0 – Low Risk of Heart Disease**
- **1 – High Risk of Heart Disease**

### Model Preprocessing

The application performs the following operations:

1. Collects input features from the user.
2. Converts categorical values into the expected encoded feature format.
3. Aligns input features with the model's expected columns.
4. Applies the saved StandardScaler.
5. Passes the processed input to the trained Logistic Regression model.
6. Displays the prediction result.

## 📊 Input Features

The application accepts the following parameters:

1) Sex
2) Chest Pain Type
3) Resting Blood Pressure
4) Cholesterol
5) Fasting Blood
6) Maximum Heart Rate
7) Exercise-Induced Angina
8) Oldpeak
9) ST Slope
10) Age
11) RestingECG

## 📂 Project Structure

```text
Heart_diseases_prediction/
│
├── app.py
│
├── LogisticRegression_heart.pkl
├── scaler.pkl
├── columns.pkl
│
├── requirements.txt
├── README.md
└── .gitignore
```

### File Description

- `app.py` – Main Streamlit application.
- `LogisticRegression_heart.pkl` – Saved trained Logistic Regression model.
- `scaler.pkl` – Saved feature scaling object.
- `columns.pkl` – Expected input feature columns.
- `requirements.txt` – Required Python libraries.
- `.gitignore` – Files excluded from Git tracking.

### 📊 Model Performance Comparison

The project evaluates five Machine Learning classification algorithms to compare their performance in predicting heart disease.

| No.|	| Machine Learning Algorithm |	| Accuracy |	| F1-Score |
| 1 |   |	Logistic Regression      |	| 86.96% |	    | 0.8857 |
| 2	|   | KNN |                         | 85.33% |      | 0.8608 |
| 3	|   | Naive bayes |                 | 85.33% |      | 0.8683 |
| 4	|   | Decision tree |               | 80.43% |      | 0.8286 |	
| 5 |   | SVM |                         | 84.78% |      | 0.8679 |


Evaluation Metrics
- Accuracy: Measures the percentage of correctly classified predictions.
- F1-Score: Harmonic mean of precision and recall, balancing both metrics.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mayuriaute73-glitch/Heart_diseases_prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Heart_diseases_prediction
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 🚀 Application Workflow

```text
User Input
    |
    v
Data Collection
    |
    v
Feature Encoding
    |
    v
Feature Alignment
    |
    v
Standard Scaling
    |
    v
Logistic Regression Model
    |
    v
Prediction
    |
    v
Low Risk / High Risk
```

## 📸 Application Screenshots

### 1. Application Interface

![Heart Disease Prediction Interface](screenshots/heart_disease_app.png)

### 2. Prediction Result

![Heart Disease Prediction Result](screenshots/prediction.png)


## 💡 Key Features

- Interactive and user-friendly Streamlit interface.
- Machine Learning-based classification.
- Real-time prediction based on user inputs.
- Saved model and preprocessing objects.
- Automated feature alignment.
- Easy-to-use web application.

## 🔮 Future Enhancements

- Compare multiple Machine Learning algorithms.
- Improve model performance through hyperparameter tuning.
- Add model evaluation metrics such as accuracy, precision, recall, F1-score and confusion matrix.
- Deploy the application on Streamlit Community Cloud.
- Improve the user interface and add interactive visualizations.
- Integrate explainable AI techniques such as SHAP.

## ⚠️ Disclaimer

This project is developed for educational and learning purposes only. Its predictions are not medical diagnoses or a substitute for professional medical advice. Always consult a qualified healthcare professional for medical evaluation.

## 👩‍💻 Author

**Mayuri Aute**

B.E. – Artificial Intelligence and Machine Learning

GitHub: [mayuriaute73-glitch](https://github.com/mayuriaute73-glitch)

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

**Thank you for visiting my project!**