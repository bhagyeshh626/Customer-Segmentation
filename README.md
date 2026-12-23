# Customer Segmentation

A Streamlit application for assigning customers to segments using a K-Means clustering model. The project includes exploratory analysis and model training in a Jupyter notebook, the trained scaler and clustering model, and a small web interface for making predictions.

## Overview

The analysis uses customer demographics and purchasing behavior to create six K-Means clusters. The model uses these seven features:

- Age
- Income
- Total_Spending
- NumWebPurchases
- NumStorePurchases
- NumWebVisitsMonth
- Recency

The project repository includes:

- `Analysis_Model.ipynb` — data exploration, preprocessing, feature engineering, clustering analysis, and model export
- `customer_segmentation.csv` — customer marketing dataset
- `kmeans_model.pkl` — trained six-cluster K-Means model
- `scaler.pkl` — fitted feature scaler
- `segmentation.py` — Streamlit prediction application

## Dataset

`customer_segmentation.csv` contains 29 columns of customer demographics, household details, purchase channels, campaign response, and spending history. The notebook derives `Age` and `Total_Spending` from the source fields and uses the features listed above for clustering.

## Requirements

- Python 3.8 or later
- pip

The application uses Streamlit, pandas, NumPy, scikit-learn, and joblib. You can install the main packages with:

```bash
pip install streamlit pandas numpy scikit-learn joblib
```

The notebook also uses Matplotlib and Seaborn:

```bash
pip install matplotlib seaborn jupyter
```

## Setup and Run

From a terminal, change to the project directory and start Streamlit:

```bash
cd "D:\int\project 2\Customer Segmentation"
streamlit run segmentation.py
```

Open the local URL printed by Streamlit (normally `http://localhost:8501`). Enter customer values and select **Predict Segment** to receive a cluster label.

> Run the application from the project root so that `kmeans_model.pkl` and `scaler.pkl` are loaded from the relative paths used by `segmentation.py`.

## Rebuilding the Analysis

Open `Analysis_Model.ipynb` in Jupyter:

```bash
jupyter notebook Analysis_Model.ipynb
```

Run the notebook from the project root. It reads `customer_segmentation.csv`, prepares the features, scales the data, evaluates candidate cluster counts, fits a six-cluster K-Means model, and exports `scaler.pkl` and `kmeans_model.pkl`.

If you retrain or replace the model, ensure that the exported scaler and K-Means model use the same seven features and feature order shown above.

## Project Structure

```text
.
|-- Analysis_Model.ipynb
|-- customer_segmentation.csv
|-- kmeans_model.pkl
|-- scaler.pkl
|-- segmentation.py
`-- README.md
```

## Current Application Note

The checked-in `segmentation.py` contains a variable-name mismatch (`total_Spending` is referenced when the input variable is named `total_spending`). It also expects the seven-column input layout used by the notebook. If the app raises a `NameError` or a feature-name warning/error, correct the variable name and align the input DataFrame column names and order with the training features before running it.
