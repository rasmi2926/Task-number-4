# Task 4: Classification with Logistic Regression

## 📌 Objective
Build a binary classification model using Logistic Regression to predict whether a breast tumor is **Malignant (M)** or **Benign (B)** using the Breast Cancer Wisconsin Dataset.

---

## 📂 Dataset
**Dataset:** Breast Cancer Wisconsin Dataset

The dataset contains various features computed from digitized images of breast mass cell nuclei. The target variable is **Diagnosis**, where:
- **M = Malignant (1)**
- **B = Benign (0)**

---

## 🛠️ Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

---

## 🚀 Steps Performed

1. Imported the required libraries.
2. Loaded the Breast Cancer dataset.
3. Removed unnecessary columns (`id` and `Unnamed: 32`).
4. Converted the diagnosis column into numeric values.
5. Split the dataset into training and testing sets.
6. Standardized the feature values using `StandardScaler`.
7. Trained a Logistic Regression model.
8. Predicted the test data.
9. Evaluated the model using:
   - Confusion Matrix
   - Precision
   - Recall
   - F1-Score
   - ROC-AUC Score
10. Plotted the ROC Curve.
11. Experimented with different probability thresholds for classification.
12. Explained the sigmoid function used by Logistic Regression.

---

## 📊 Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

---

## 📈 Results

The Logistic Regression model achieved high classification performance on the Breast Cancer dataset. The confusion matrix, classification report, and ROC curve indicate that the model effectively distinguishes between malignant and benign tumors.

---

## 📚 Concepts Learned

- Binary Classification
- Logistic Regression
- Sigmoid Function
- Feature Scaling
- Train-Test Split
- Confusion Matrix
- Precision and Recall
- ROC Curve
- ROC-AUC Score
- Threshold Tuning

---

## 📁 Project Structure

```
Task-4-Logistic-Regression/
│── Logistic_Regression.ipynb
│── data.csv
│── README.md
```

---

## ▶️ How to Run

1. Clone this repository.
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib scikit-learn
   ```
3. Open `Logistic_Regression.ipynb`.
4. Run all cells in sequence.

---

## ✅ Outcome

Successfully built and evaluated a binary classification model using Logistic Regression. The project demonstrates the complete machine learning workflow, including data preprocessing, model training, evaluation, ROC analysis, and threshold tuning.
