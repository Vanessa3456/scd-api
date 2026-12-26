# Sickle Cell Hemoglobin Prediction API

A Flask API that predicts future hemoglobin for people with sickle cell disease, using an XGBoost model.

> Research prototype. It is not yet a medical device and must not be used for diagnosis or treatment.

## Run it

```bash
pip install -r requirements.txt
python app.py
```

The API runs at `http://localhost:5000`.

## Model

XGBoost regression: MAE 0.429 g/dL, R² 0.876.

## Related

Mobile app: https://github.com/Vanessa3456/scd

## Author

Rose Vanessa Paul
