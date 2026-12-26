# ❤️ 10-Year Heart Disease Risk Screener

An interactive Machine Learning web application that estimates a patient's 10-year Coronary Heart Disease (CHD) risk using health, lifestyle, and medical history information.

Built using Python, Logistic Regression, Scikit-learn and Streamlit, this project demonstrates how Machine Learning can be used for healthcare risk-screening research.

## 🚀 Project Overview

The application uses a trained Logistic Regression model based on the Framingham Heart Study dataset to estimate the probability of developing coronary heart disease within 10 years.

Users can enter patient information through an interactive dashboard and view estimated risk, contributing factors, and model evaluation metrics.

## ✨ Key Features

- **Heart Disease Risk Prediction:** Estimates 10-year CHD risk using a trained ML model.
- **Interactive Dashboard:** Simple interface built with Streamlit.
- **Risk Classification:** Displays Low, Moderate, and High risk categories.
- **Risk Factor Analysis:** Visualizes the seven most influential patient-specific model factors.
- **What-if Analysis:** Compares estimated risk under hypothetical changes in smoking and blood pressure inputs.
- **Model Evaluation:** Displays ROC-AUC, Recall, and Precision metrics.
- **Limitations Section:** Explains dataset limitations and model reliability considerations.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Logistic Regression
- Joblib
- Streamlit
- Altair
- JSON

## 📂 Project Structure

```text
HDS/
│
├── app.py
├── metrics.json
├── model.joblib
├── requirements.txt
└── README.md
```

### File Description

| File | Description |
|---|---|
| app.py | Main Streamlit application |
| metrics.json | Stores model features, evaluation metrics and other configuration data |
| model.joblib | Saved trained Logistic Regression pipeline |
| requirements.txt | Required Python dependencies |
| README.md | Project documentation |

## 📊 Input Features

The application accepts the following patient information:

**Basic Information**
- Age
- Sex
- Education level

**Lifestyle Information**
- Current smoking status
- Cigarettes per day
- Body Mass Index (BMI)

**Medical History**
- Blood pressure medication
- Previous stroke
- Hypertension
- Diabetes

**Health Measurements**
- Total cholesterol
- Systolic blood pressure
- Diastolic blood pressure
- Heart rate
- Glucose level

## 📈 Model Evaluation

The application displays the following evaluation metrics from `metrics.json`:

- Cross-validation ROC-AUC
- Test ROC-AUC
- Recall at 20% risk threshold
- Precision at 20% risk threshold

Accuracy alone is not sufficient for evaluating an imbalanced healthcare dataset, so the project emphasizes ROC-AUC, Recall, and Precision.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/priya77177/hds.git
```

### 2. Navigate to the Project Directory

```bash
cd hds
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

### 5. Open the Application

After running the command, Streamlit will provide a local URL in your terminal. Open that URL in your web browser.

## 🧠 Machine Learning Workflow

1. Load the trained Machine Learning pipeline.
2. Read model evaluation metrics from JSON.
3. Collect patient information through the dashboard.
4. Prepare the input data in the required feature format.
5. Generate prediction probabilities using `predict_proba()`.
6. Classify the estimated risk into illustrative risk categories.
7. Display risk factors, what-if comparisons and model metrics.

## ⚠️ Limitations and Disclaimer

- This project is an educational Machine Learning demonstration.
- The model is based on the Framingham Heart Study dataset.
- The original dataset may not represent every population, particularly populations outside its original study setting.
- The model does not include every possible health or lifestyle factor.
- Risk categories are illustrative and are not clinical guidelines.
- Predictions should not be used for medical diagnosis, treatment decisions or personal health assessments.

## 👨‍💻 Author

**Priya Ranjan Pandey**

GitHub: https://github.com/priya77177

## ⭐ Acknowledgement

This project uses the Framingham Heart Study dataset as the basis for demonstrating Machine Learning-based heart disease risk screening.

---

**If you find this project interesting, consider giving the repository a star!**
