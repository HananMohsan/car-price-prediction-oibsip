
# Car Price Prediction

This project is focused on predicting car prices using machine learning techniques. It uses a dataset of used cars and trains a model to estimate prices based on features.

## Dataset
- Rows: 301
- Columns: 9
- Features: Car_Name, Year, Selling_Price, Present_Price, Driven_kms, Fuel_Type, Selling_type, Transmission, Owner

## Project Structure
- `car data.csv` - Dataset used for training and evaluation.
- `Car Price Prediction.ipynb` - Jupyter Notebook with preprocessing, model training, and evaluation.
- `car_price_predictor_model.pkl` - Trained ML model.
- `Car_Price_Prediction_Report.pdf` - Detailed project report.

## Requirements
All dependencies are listed in `requirements.txt`.

## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Open the notebook for step-by-step explanation:
   ```bash
   jupyter notebook "Car Price Prediction.ipynb"
   ```

3. Use the trained model in Python:
   ```python
   import joblib
   model = joblib.load("car_price_predictor_model.pkl")
   prediction = model.predict([[...]])
   ```

## Conclusion
The model provides reliable car price predictions which can be useful for buyers, sellers, and dealerships.
