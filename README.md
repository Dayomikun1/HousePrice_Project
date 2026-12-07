# House Price Prediction — Random Forest Regression

An end-to-end machine-learning demonstration that estimates house sale prices from six property attributes through a Flask web form.

## Overview
- **Task:** Predict continuous house sale price (`SalePrice`)
- **Algorithm:** Random Forest Regressor, 200 trees (`random_state=42`)
- **Tools:** Python, pandas, scikit-learn, joblib, Flask, HTML
- **Model artifact:** `model/house_price_model.pkl`

## Input features

| Feature | Meaning |
|---|---|
| `OverallQual` | Overall property quality |
| `GrLivArea` | Above-ground living area |
| `TotalBsmtSF` | Basement area |
| `GarageCars` | Garage capacity |
| `BedroomAbvGr` | Above-ground bedrooms |
| `YearBuilt` | Construction year |

## Methodology
The script `model/model_development.py` reads `train.csv`, selects these six features, fills missing feature values with medians, and splits data 80/20 for training and testing. A scikit-learn pipeline scales numeric features and trains the Random Forest. It evaluates MAE, MSE, RMSE and R², then serializes the pipeline with joblib. No numerical evaluation scores are claimed without saved output.

## Run locally

```bash
git clone https://github.com/Dayomikun1/HousePrice_Project.git
cd HousePrice_Project
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000/` and submit the property attributes. The Flask application loads the saved pipeline and formats the resulting predicted price in dollars.

To retrain, run `python model_development.py` from the `model/` directory.

## Main files
- `app.py` — prediction form route
- `templates/index.html` — front-end interface
- `model/model_development.py` — training and evaluation
- `model/train.csv` — training data
- `model/house_price_model.pkl` — serialized model
- `requirements.txt` — dependencies

**Demo:** [House Price Web App](https://houseprice-project-5xrf.onrender.com) (URL recorded in the repository; current availability not independently verified).

## Limitations
Predictions are statistical estimates, not licensed property appraisals. The app has no documented model monitoring or verified production-level validation, and results may not generalize beyond the training data.
