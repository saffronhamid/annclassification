# 🔮 ANN Classification – Customer Churn Prediction

This repository contains a complete, ready-to-run Python application that builds, trains, evaluates, and deploys an **Artificial Neural Network (ANN)** model for binary classification of customer churn (whether a customer will leave a service).

---

## 📌 What the Project Does
The project demonstrates an end-to-end ML workflow with:

- **Data preprocessing** – load the `Churn_Modelling.csv` dataset, encode categorical variables (`Gender`, `Geography`), scale numeric features, and split into training/validation sets.  
- **Model definition** – a Keras-based ANN with multiple dense layers, dropout for regularisation, and a sigmoid output layer for binary classification.  
- **Training & evaluation** – model fitting with early stopping, training curve visualisation, and generation of metrics (confusion matrix, ROC-AUC).  
- **Prediction interface** – a Streamlit web app (`app.py`) that allows users to input new customer details and receive a churn probability in real time.  
- **Experimentation notebooks** – Jupyter notebooks (`experiments.ipynb`, `hyperparametertuningann.ipynb`, `salaryregression.ipynb`) exploring hyperparameter tuning, model variants, and a regression example.

---

## 📂 Main Components
| File / Directory | Purpose |
|------------------|---------|
| `app.py` | Streamlit front-end for interactive churn prediction |
| `prediction.ipynb` | Demonstrates loading the trained model and making batch predictions |
| `model.h5` | Saved Keras ANN model |
| `scaler.pkl` | `StandardScaler` object for numeric features |
| `label_encoder_gender.pkl` | `LabelEncoder` for the *Gender* column |
| `onehot_encoder_geo.pkl` | `OneHotEncoder` for the *Geography* column |
| `requirements.txt` | Dependencies (TensorFlow, scikit-learn, pandas, Streamlit, etc.) |
| `Churn_Modelling.csv` | Dataset for training and validation |
| `experiments.ipynb` | Walkthrough of preprocessing, training, and evaluation |
| `hyperparametertuningann.ipynb` | Hyperparameter tuning with Keras-Tuner/Scikit-Learn |
| `salaryregression.ipynb` | Auxiliary example applying ANN to regression |
| `README.md` | This file |

---

## ⚙️ How to Run the Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/saffronhamid/annclassification.git
   cd annclassification
