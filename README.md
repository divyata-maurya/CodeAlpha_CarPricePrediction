# Car Price Prediction using Machine Learning

## 📌 Project Overview

This project is a Machine Learning based Car Price Prediction system developed using Python.

The model predicts the selling price of a car based on various features such as:
- Manufacturing Year
- Present Price
- Kilometers Driven
- Fuel Type
- Transmission Type
- Owner History

---

## 📂 Dataset Information

The dataset contains the following features:

| Feature | Description |
|---|---|
| Car_Name | Name of the car |
| Year | Manufacturing year |
| Selling_Price | Selling price of the car |
| Present_Price | Current showroom price |
| Driven_kms | Kilometers driven |
| Fuel_Type | Petrol / Diesel / CNG |
| Selling_type | Dealer / Individual |
| Transmission | Manual / Automatic |
| Owner | Number of previous owners |

---

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis (EDA)

Performed:
- Data inspection
- Correlation analysis
- Heatmaps
- Scatterplots
- Data preprocessing
- Categorical data encoding

---

## 🤖 Machine Learning Model

### Model Used
- Linear Regression

### Workflow
1. Data Loading
2. Data Cleaning
3. Feature Engineering
4. Encoding Categorical Data
5. Train-Test Split
6. Model Training
7. Prediction
8. Model Evaluation

---

## 📈 Model Evaluation

The model was evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

The model achieved strong prediction accuracy.

---

## 🔮 Car Price Prediction

Example:

```python
new_car = [[2018, 5.5, 30000, 0, 0, 1, 1, 1]]

prediction = model.predict(new_car)
```

---

## 📁 Project Structure

```text
CodeAlpha_CarPricePrediction
│
├── car_price_prediction.ipynb
├── car_price_model.pkl
├── requirements.txt
├── README.md
└── images
```

---

## ▶️ How to Run

1. Install libraries

```bash
pip install -r requirements.txt
```

2. Open Jupyter Notebook

```bash
jupyter notebook
```

3. Run:
`car_price_prediction.ipynb`

---

## 🎯 Project Outcome

Successfully built a Machine Learning regression model capable of predicting car selling prices based on car features and specifications.

---

## 👨‍💻 Author

Divyata Maurya