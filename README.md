``````markdown path="README.md"
# High‑Level Summary of the **ANN Classification** Repository

## What the project does
This repository contains a complete, ready‑to‑run Python application that builds, trains, evaluates, and deploys an **Artificial Neural Network (ANN)** model for binary classification of customer churn (whether a customer will leave a service).  
Key functionalities include:

- **Data preprocessing** – loading the `Churn_Modelling.csv` dataset, encoding categorical variables (`Gender`, `Geography`), scaling numeric features, and splitting into training/validation sets.  
- **Model definition** – a Keras‑based ANN with several dense layers, dropout for regularisation, and a sigmoid output for binary prediction.  
- **Training & evaluation** – model fitting with early‑stopping, visualization of loss/accuracy curves, and generation of classification metrics (confusion matrix, ROC‑AUC).  
- **Prediction interface** – a Streamlit web app (`app.py`) that lets users input new customer data and obtain a churn probability in real time.  
- **Experimentation notebooks** – Jupyter notebooks (`experiments.ipynb`, `hyperparametertuningann.ipynb`, `salaryregression.ipynb`) that explore model variants, hyper‑parameter tuning, and a separate salary‑regression example.

## Main components
| File / Directory | Purpose |
|------------------|---------|
| `app.py` | Streamlit front‑end for interactive churn prediction. |
| `prediction.ipynb` | Demonstrates loading the saved model and making batch predictions. |
| `model.h5` | Serialized Keras ANN model (trained on the churn data). |
| `scaler.pkl` | `StandardScaler` object used to normalise input features. |
| `label_encoder_gender.pkl` | `LabelEncoder` for the *Gender* column. |
| `onehot_encoder_geo.pkl` | `OneHotEncoder` for the *Geography* column. |
| `requirements.txt` | Python dependencies (TensorFlow, pandas, scikit‑learn, Streamlit, etc.). |
| `Churn_Modelling.csv` | Raw dataset used for training and evaluation. |
| `venv/` | A self‑contained virtual environment (Python 3.11) with all compiled binaries and libraries required to run the project on Windows. |
| `experiments.ipynb` | Notebook with step‑by‑step model building, training curves, and performance analysis. |
| `hyperparametertuningann.ipynb` | Shows how to tune layer sizes, learning rate, batch size, etc., using Keras‑Tuner/Scikit‑Learn wrappers. |
| `salaryregression.ipynb` | An auxiliary example applying a similar ANN architecture to a regression problem. |
| `README.md` (this file) | Provides an overview, installation instructions, and usage guidelines. |

## How to run the project
1. **Clone the repo**  
   ```bash
   git clone https://github.com/saffronhamid/annclassification.git
   cd annclassification
   ```

2. **Activate the bundled virtual environment (Windows)**  
   ```bash
   .\venv\Scripts\activate
   ```

   *If you prefer your own environment, create one with Python 3.11 and install the packages from `requirements.txt`.*

3. **Install dependencies (if not using the bundled venv)**  
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the Streamlit app**  
   ```bash
   streamlit run app.py
   ```

   The web UI will open in your browser, where you can fill in customer details and receive a churn probability.

5. **Run the notebooks**  
   Open any of the `.ipynb` files in JupyterLab/Notebook to explore data preprocessing, model training, or hyper‑parameter tuning.

## Key technologies
- **TensorFlow / Keras** – building and training the ANN.  
- **pandas / numpy** – data manipulation and numerical operations.  
- **scikit‑learn** – preprocessing utilities (`StandardScaler`, `LabelEncoder`, `OneHotEncoder`) and model evaluation metrics.  
- **Streamlit** – lightweight web framework for the interactive UI.  
- **scikeras** – (optional) bridge between Keras and scikit‑learn for hyper‑parameter search.  

## Why this repo is useful
- **End‑to‑end example**: From raw CSV to a deployed prediction service, covering the whole ML pipeline.  
- **Reproducible environment**: The included `venv` ensures that all binary dependencies (TensorFlow, OpenSSL, etc.) are available on Windows without extra setup.  
- **Educational value**: Notebooks explain each step, making it a solid learning resource for newcomers to deep learning and churn analysis.  

Feel free to explore the notebooks, tweak the network architecture, or adapt the Streamlit UI for your own classification problems!
