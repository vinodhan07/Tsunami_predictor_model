# 🌊 Tsunami Prediction Using 10 Machine Learning Models

## 📘 Overview
This project aims to predict the likelihood of a **tsunami occurrence** following an earthquake using **ten different machine learning models**. The models are trained and evaluated on a dataset containing various seismic and geographical features related to earthquakes.

By comparing multiple algorithms, the project identifies the best-performing model and saves it as `best_model.pkl` for deployment or future use.

---

## 🧠 Machine Learning Models Used
The notebook implements and compares the following models:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Gradient Boosting Classifier
5. XGBoost Classifier
6. LightGBM Classifier
7. Support Vector Machine (SVM)
8. K-Nearest Neighbors (KNN)
9. Naive Bayes
10. Neural Network (MLP Classifier)

---

## 📂 Project Structure
```
├── tsunami-prediction-with-10-ml-models.ipynb  # Main notebook with all code and results
├── earthquake_data_tsunami.csv                  # Dataset used for training and testing
├── best_model.pkl                               # Saved best-performing ML model
├── README.md                                    # Project documentation (this file)
```

---

## 🧩 Dataset Information
**File:** `earthquake_data_tsunami.csv`

**Description:**
The dataset contains earthquake-related features such as magnitude, depth, location, and tsunami occurrence (binary target).

**Example Features:**
- latitude
- longitude
- depth
- magnitude
- location_source
- mag_type
- alert
- tsunami → *Target variable (1 = tsunami occurred, 0 = no tsunami)*

---

## ⚙️ Requirements
Install the following dependencies:

```bash
pip install numpy pandas scikit-learn xgboost lightgbm matplotlib seaborn joblib
```

Or install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run the Project
1. Clone this repository (or download files):
   ```bash
   git clone https://github.com/your-username/tsunami-prediction.git
   cd tsunami-prediction
   ```

2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook tsunami-prediction-with-10-ml-models.ipynb
   ```

3. Run all cells to:
   - Load and preprocess the dataset
   - Train 10 ML models
   - Compare performance
   - Save the best model

4. Load the trained model (optional):
   ```python
   import joblib
   model = joblib.load('best_model.pkl')
   prediction = model.predict([[latitude, longitude, depth, magnitude]])
   print("Predicted Tsunami:", prediction)
   ```

---

## 📊 Model Evaluation
The notebook compares all models using:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score

The best-performing model is saved as `best_model.pkl`.

---

## 🏆 Results
- **Best Model:** Random Forest / XGBoost (depending on notebook results)
- **Accuracy:** ~90% (update this based on your actual notebook results)
- The saved model can be directly used for real-time tsunami prediction tasks.

---

## 📈 Future Improvements
- Integrate live earthquake data from APIs (e.g., USGS)
- Deploy as a web app using Flask or FastAPI
- Add deep learning models for improved accuracy
- Build a real-time alert system using the trained model

---

## 👨‍💻 Author
**Vinodhan**
📧 vinovb21@gmail.com
🔗 [GitHub Profile](https://github.com/vinodhan07)
