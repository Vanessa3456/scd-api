# Sickle Cell Hemoglobin Prediction API

A Flask API that predicts future hemoglobin for people with sickle cell disease, using an XGBoost model.

> Research prototype. It is not a medical device and must not be used for diagnosis or treatment.

## Run it

```bash
pip install -r requirements.txt
python app.py
```

The API runs at `http://localhost:5000`.

## Endpoint

`POST /predict`

Send one patient record as JSON. The expected column names are stored in `scd_hb_model_columns.joblib`. Missing columns are filled with 0.

Response:

```json
{ "predicted_future_hb": 9.8 }
```

The number above is only an example.

## Model

XGBoost regression: MAE 0.429 g/dL, R² 0.876.

## Related

Mobile app: https://github.com/Vanessa3456/scd

## Author

Rose Vanessa Paul
