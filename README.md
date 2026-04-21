# hoursvsscoresdataset_linearregression
# 📊 Hours vs Scores — Linear Regression

This project demonstrates a simple **Linear Regression** model that predicts student scores based on the number of hours studied.

---

## 📁 Project Overview

The goal is to understand the relationship between:

* **Independent Variable (X):** Hours studied
* **Dependent Variable (Y):** Scores obtained

We use a basic linear regression model to find the best-fit line:
[
Y = mX + c
]

---

## 🧰 Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

---

## 📊 Dataset

The dataset consists of two columns:

| Hours Studied | Score |
| ------------- | ----- |
| 1.1           | 17    |
| 2.0           | 21    |
| 3.2           | 37    |
| ...           | ...   |

---

## 🚀 Steps Involved

1. Import libraries
2. Load dataset
3. Visualize data
4. Split data into training and testing sets
5. Train the Linear Regression model
6. Make predictions
7. Evaluate the model

---

## 📈 Model Training

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

---

## 🔮 Predictions

```python
y_pred = model.predict(X_test)
```

---

## 📉 Visualization

```python
import matplotlib.pyplot as plt

plt.scatter(X, y, color='blue')
plt.plot(X, model.predict(X), color='red')
plt.xlabel("Hours Studied")
plt.ylabel("Scores")
plt.title("Hours vs Scores")
plt.show()
```

---

## 📌 Results

* The model shows a **positive linear relationship** between hours studied and scores.
* As study hours increase, scores tend to increase.

---

## 🧠 Conclusion

Linear Regression provides a simple yet effective way to model relationships between variables. This project is a great starting point for beginners in machine learning.

---

## 📎 How to Run

1. Clone the repository
2. Install dependencies:

   ```bash
   pip install numpy pandas matplotlib scikit-learn
   ```
3. Run the script:

   ```bash
   python main.py
   ```

---

## ✨ Future Improvements

* Use larger datasets
* Try polynomial regression
* Evaluate using more metrics

---

## 👨‍💻 Author

Your Name

---
