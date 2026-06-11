# Titanic Survival Prediction - Machine Learning

## 📌 Project Goal
Predict whether a passenger survived or died using Machine Learning.

## 📊 Dataset
- **Source:** Kaggle Titanic Competition
- **Rows:** 891 passengers

## 🤖 Model Used
- Logistic Regression
- Scikit-learn

## 📈 Model Performance
- **Accuracy:** 81.01%

**Confusion Matrix:**
|                | Predicted Died | Predicted Survived |
|----------------|----------------|--------------------|
| Actually Died   | 92             | 13                 |
| Actually Survived | 21           | 53                 |

## 🔍 Features Used
- Pclass (Passenger class)
- Sex (Male/Female)
- Age
- SibSp (Siblings/Spouse)
- Parch (Parents/Children)
- Fare

## 🛠️ Tools Used
- Python (Pandas, NumPy)
- Scikit-learn
- Google Colab

## 📂 Files
- `titanic_ml.py` - Complete ML code
- `train.csv` - Dataset

## 🚀 How to Run
```bash
python titanic_ml.py
