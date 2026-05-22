# Heart Disease Prediction — Explainable Machine Learning

![Language](https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python)
![Library](https://img.shields.io/badge/Library-scikit--learn-orange?style=for-the-badge&logo=scikitlearn)
![XAI](https://img.shields.io/badge/Explainability-SHAP%20%7C%20LIME-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

A machine learning project that predicts heart disease from clinical data and explains every prediction using SHAP and LIME — bridging the gap between model accuracy and clinical trust.

---

## Overview

Most high-performing ML models are black boxes. In healthcare, this is a serious problem — a doctor cannot act on a prediction they cannot understand. This project tackles that directly.

Using the UCI Cleveland Heart Disease dataset, three classification models are built, tuned, and compared. The best model is then made fully transparent using two leading Explainable AI (XAI) techniques:

- **SHAP** — explains which features drive predictions across the entire population
- **LIME** — explains individual patient predictions at the point of care

---

## File Structure

```
heart-disease-prediction/
│
├── notebooks/
│   └── heart_disease_prediction.ipynb    # Full analysis notebook
├── docs/
│   └── project_report.pdf                # Detailed written report
├── requirements.txt                      # Python dependencies
└── README.md
```

---

## Dataset

**UCI Cleveland Heart Disease Dataset**
- 303 patient records, 14 clinical features
- 6 records removed due to missing values → 297 clean records
- Binary classification: 0 = No Disease, 1 = Disease
- Source: [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/heart+disease)

**Key features used:**

| Feature | Description |
|---|---|
| age | Age in years |
| sex | Sex (1 = male, 0 = female) |
| cp | Chest pain type (0–3) |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol |
| thalach | Maximum heart rate achieved |
| ca | Number of major vessels (0–3) |
| thal | Thalassemia type |
| target | 0 = No Disease, 1 = Disease |

---

## Models and Results

All three models were tuned using 5-fold cross-validation GridSearchCV.

| Model | Accuracy | F1 Score | Best Parameters |
|---|---|---|---|
| K-Nearest Neighbors | 88.9% | 0.875 | k=11 |
| Logistic Regression | 86.7% | 0.842 | C=0.01 |
| Decision Tree | 73.3% | 0.684 | max_depth=3 |

**Why Logistic Regression was chosen for XAI despite KNN having higher accuracy:**
KNN is a black-box model — it cannot produce reliable SHAP or LIME explanations. Logistic Regression provides probabilistic outputs and a white-box structure, making it far more suitable for clinical deployment where every prediction must be explainable and auditable.

---

## Explainability

### SHAP — Global (Population Level)

SHAP values reveal which features matter most across all patients. Results aligned with established cardiology:

- **Thal (Thalassemia)** — strongest predictor; reversible defect status strongly signals disease
- **ca (Major Vessels)** — direct measure of coronary blockage; clear positive correlation with risk
- **thalach (Max Heart Rate)** — inverse relationship with risk; high heart rate indicates strong cardiac health

### LIME — Local (Patient Level)

LIME explains individual predictions. Three clinical scenarios were analysed:

| Case | Risk | Key Factors |
|---|---|---|
| Low Risk | 0% | Normal ST-segment outweighed exercise-induced angina |
| High Risk | 98% | Asymptomatic chest pain + high vessel blockage (ca=3) |
| Borderline | 51% | Conflicting markers — abnormal ST-slope vs healthy age indicators |

The borderline case is the most valuable clinically — LIME visualises uncertainty so a doctor knows when to order further tests.

---

## How to Run

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Open the notebook:**
```bash
jupyter notebook notebooks/heart_disease_prediction.ipynb
```

Or open directly in [Google Colab](https://colab.research.google.com) — no local setup needed.

---

## Key Findings

- Predictive accuracy and clinical explainability are not mutually exclusive
- SHAP is best for global auditing and regulatory compliance
- LIME is best for point-of-care decisions on individual patients
- The False Negative rate (10 cases) suggests lowering the classification threshold from 0.5 to 0.4 for real hospital screening

---

## Technologies Used

- Python 3
- pandas, numpy — data handling
- scikit-learn — model building, tuning, evaluation
- matplotlib, seaborn — visualisation
- SHAP — global explainability
- LIME — local explainability

---

## Further Reading

Full methodology, literature review, and clinical analysis available in [`docs/project_report.pdf`](docs/project_report.pdf)

---

## Author

**Bibek Chaudhary**
📧 bibekchaudhary6362@gmail.com
🐙 [github.com/bibekchaudhary6362-hash](https://github.com/bibekchaudhary6362-hash)

---

*Built in Python · Shared for portfolio and educational purposes*
