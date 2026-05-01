# 🏥 Multiple Disease Prediction System

> An end-to-end ML pipeline that predicts **Diabetes, Heart Disease, and Kidney Disease** with up to 95% accuracy — wrapped in a Streamlit interface built for non-technical users.

---

## 🎯 What This Does

Most ML projects stop at model training. This one goes further.

Three independently trained models are packaged into a single Streamlit web app where anyone — a doctor, a patient, a non-data-scientist — can enter clinical inputs and get a real-time diagnostic prediction. No code. No terminal. No dependency on a data specialist.

That was the design goal: **not just accuracy, but usability**.

---

## ✨ Features

- 🔬 Predicts **3 diseases** from a single unified interface
- 📊 95% accuracy on diabetes prediction (SVM); validated via ROC curve analysis
- 🧠 Feature engineering + hyperparameter tuning for each model independently
- 💾 Serialised `.pkl` model files — fast inference, no retraining on every run
- 🖥️ Streamlit dashboard — zero technical knowledge required to operate
- 📁 Clean separation: one notebook per disease, one model per disease

---

## 🩺 Diseases Covered

| Disease | Dataset | Algorithm | Accuracy |
|---|---|---|---|
| Diabetes | Pima Indians Diabetes Dataset | SVM | ~95% |
| Heart Disease | Cleveland Heart Disease Dataset | Logistic Regression / RF | ~85%+ |
| Kidney Disease | UCI Chronic Kidney Disease Dataset | Random Forest | ~95%+ |

---

## 🛠 Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Scikit-learn | Model training, evaluation |
| Pandas | Data loading, feature engineering |
| Streamlit | Interactive web interface |
| Pickle | Model serialisation |
| Matplotlib / Seaborn | ROC curves, EDA visualisation |

---

## 📁 Project Structure

```
MULTIPLE-DISEASE-PREDICTION-SYSTEM/
│
├── app.py                                          # Streamlit app — unified interface for all 3 models
│
├── Advance Project Diabetes Prediction Using ML.ipynb      # Model training: Diabetes
├── Advance Project Heart Disease Prediction Using ML.ipynb # Model training: Heart Disease
├── Advance Project Kidney Disease Prediction Using ML.ipynb# Model training: Kidney Disease
│
├── diabetes.pkl                                    # Serialised diabetes model
├── heart.pkl                                       # Serialised heart disease model
├── kidney.pkl / kindey.pkl                         # Serialised kidney disease model
│
├── diabetes.csv                                    # Diabetes dataset
├── heart.csv                                       # Heart disease dataset
├── kidney_disease.csv / data.csv                   # Kidney disease dataset
│
├── roc_diabetes.jpeg                               # ROC curve — Diabetes model
├── roc_heart.jpeg                                  # ROC curve — Heart model
├── roc_kidney.jpeg                                 # ROC curve — Kidney model
│
└── PE_diabetes.jpeg / PE_heart.jpeg / PE_kidney.jpeg       # Prediction examples (screenshots)
```

---

## ⚙️ Getting Started

### Prerequisites

```bash
pip install streamlit scikit-learn pandas numpy pickle5
```

### Run the App

```bash
git clone https://github.com/pallavigowda620/-MULTIPLE-DISEASE-PREDICTION-SYSTEM.git
cd -MULTIPLE-DISEASE-PREDICTION-SYSTEM
streamlit run app.py
```

The app opens at `http://localhost:8501`

---

## 🧪 How It Works

### Training Pipeline (per disease)
1. Load and explore dataset (EDA, null handling, class balance check)
2. Feature selection and engineering
3. Train/test split (80/20)
4. Model training with hyperparameter tuning
5. Evaluate: accuracy, confusion matrix, ROC-AUC curve
6. Serialise best model to `.pkl`

### Inference (Streamlit app)
1. User selects disease type from sidebar
2. Enters clinical values via input fields
3. App loads the corresponding `.pkl` model
4. Returns prediction: **Positive / Negative** in real time

---

## 📈 Model Validation

ROC curves for all three models are included in the repo — showing true positive rate vs false positive rate across thresholds.

| Model | ROC Curve |
|---|---|
| Diabetes | `roc_diabetes.jpeg` |
| Heart Disease | `roc_heart.jpeg` |
| Kidney Disease | `roc_kidney.jpeg` |

---

## 💡 Design Decisions Worth Noting

- **Why separate notebooks per disease?** Each disease has different features, class imbalance profiles, and optimal algorithms. Keeping them separate makes iteration cleaner and prevents cross-contamination of preprocessing steps.
- **Why Streamlit over Flask/Django?** The target user is non-technical. Streamlit gave the fastest path from model to usable interface without frontend overhead.
- **Why pickle over ONNX/joblib?** Simplicity for a single-platform deployment. For production at scale, joblib would be preferable.

---

## 🚀 Future Improvements

- [ ] Add confidence scores alongside predictions
- [ ] Expand to 5+ diseases
- [ ] Deploy on Streamlit Cloud (public URL)
- [ ] Add explainability layer (SHAP values) so users understand *why* a prediction was made
- [ ] Add patient history tracking across sessions

---

## 👩‍💻 Author

**Pallavi Jattu Gowda**
MCA Graduate | Bangalore, India
[LinkedIn](https://www.linkedin.com/in/pallavi-gowda-885646223) · [GitHub](https://github.com/pallavigowda620)

---

## 📄 License

Open source under the [MIT License](LICENSE).
