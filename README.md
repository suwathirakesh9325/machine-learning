# machine-learning
# 🏠 Bengaluru House Price Prediction Web App

A Machine Learning powered web application that predicts house prices in Bengaluru based on user inputs like **location, square footage, number of bedrooms (BHK), and bathrooms**.

This project demonstrates an **end-to-end ML workflow**:

* Data Cleaning & Feature Engineering
* Model Training & Evaluation
* Model Serialization using Pickle
* REST API using Flask
* Frontend Integration (HTML, CSS, JavaScript)
* Local Deployment

---

## 📌 Project Overview

Real estate price prediction helps buyers, sellers, and investors estimate property values.
This application uses a **Linear Regression model** trained on the Bengaluru housing dataset to provide instant predictions through a simple web interface.

---

## ⚙️ Tech Stack

| Layer            | Technology                           |
| ---------------- | ------------------------------------ |
| Data Analysis    | Pandas, NumPy, Matplotlib            |
| Machine Learning | Scikit-learn                         |
| Backend API      | Flask                                |
| Frontend         | HTML, CSS, JavaScript                |
| Model Storage    | Pickle                               |
| Deployment       | Localhost (can be extended to cloud) |

---

## 📂 Project Structure

```
bengaluru_price_app/
│
├── app.py                              # Flask backend
├── banglore_home_prices_model.pickle   # Trained ML model
├── columns.json                        # Feature column structure
│
├── templates/
│   └── app.html                        # Web UI
│
├── static/
│   ├── app.css                         # Styling
│   └── app.js                          # Client-side logic
│
├── Bengaluru_House_Data.csv            # Dataset (optional)
└── README.md
```

---

## 🧠 Machine Learning Workflow

### 1️⃣ Data Cleaning

* Removed irrelevant columns (`area_type`, `society`, etc.)
* Handled missing values
* Converted `size` into numerical **BHK**
* Normalized `total_sqft` values (handled ranges like `1200-1500`)
* Removed outliers using:

  * Price-per-square-foot filtering
  * BHK anomaly detection

### 2️⃣ Feature Engineering

* Created `price_per_sqft`
* Reduced rare locations into **"others"**
* Applied **One-Hot Encoding** for locations

### 3️⃣ Model Selection

Compared:

* Linear Regression ✅ *(Best Performance)*
* Lasso Regression
* Decision Tree

Used:

* `ShuffleSplit Cross Validation`
* `GridSearchCV` for evaluation

### 4️⃣ Model Export

Saved using:

```
pickle.dump(model, file)
```

Stored feature columns in:

```
columns.json
```

---

## 🚀 How to Run the Project Locally

### ✅ Step 1 — Clone Repository

```
git clone https://github.com/your-username/bengaluru-price-prediction.git
cd bengaluru-price-prediction
```

---

### ✅ Step 2 — Create Virtual Environment (Recommended)

```
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

---

### ✅ Step 3 — Install Dependencies

```
pip install flask numpy pandas scikit-learn
```

---

### ✅ Step 4 — Run Flask Server

```
python app.py
```

You will see:

```
Running on http://127.0.0.1:5000/
```

---

### ✅ Step 5 — Open in Browser

```
http://127.0.0.1:5000
```

Enter house details → Get predicted price instantly 🎉

---

## 🔌 API Endpoint

### `POST /predict`

Predicts house price using JSON input.

#### Request Body:

```json
{
  "location": "Indira Nagar",
  "sqft": 1200,
  "bath": 2,
  "bhk": 2
}
```

#### Response:

```json
{
  "predicted_price": 95.43
}
```

*(Price in Lakhs INR)*

---

## 📊 Example Prediction Logic

The model constructs an input vector:

```
[Sqft, Bathrooms, BHK, Location_Encoded...]
```

Then predicts using:

```
price = model.predict(features)
```

---

## 🎯 Key Learning Outcomes

✔ Real-world data preprocessing
✔ Handling messy real estate datasets
✔ Feature encoding & dimensionality control
✔ Model evaluation with cross-validation
✔ Saving & loading ML models
✔ Building ML-powered web apps
✔ Connecting frontend to ML backend

---

## 🔮 Future Improvements

* Add Tamil Nadu / Chennai dataset support
* Deploy to Render / AWS / Azure
* Add interactive location dropdown
* Use advanced models (XGBoost, RandomForest)
* Integrate map-based predictions
* Convert to mobile app (Flutter / React Native)

---

