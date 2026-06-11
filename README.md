# Titanic Survival Prediction - Machine Learning

## 📌 Project Goal
Predict whether a passenger survived or died in the Titanic disaster using Machine Learning.

## 📊 Dataset
- **Source:** Kaggle Titanic Competition
- **Rows:** 891 passengers
- **Features:** Pclass, Sex, Age, SibSp, Parch, Fare

## 🤖 Model Used
- **Algorithm:** Logistic Regression
- **Library:** Scikit-learn

## 📈 Model Performance
- **Accuracy:** 81.01%
- **Confusion Matrix:**

|                | Predicted Died | Predicted Survived |
|----------------|----------------|--------------------|
| **Actually Died**   | 92             | 13                 |
| **Actually Survived** | 21             | 53                 |

## 🔍 Features Used
| Feature | Description |
|---------|-------------|
| Pclass | Passenger class (1st, 2nd, 3rd) |
| Sex | Male / Female |
| Age | Age in years |
| SibSp | # of siblings/spouses aboard |
| Parch | # of parents/children aboard |
| Fare | Ticket fare |

## 🛠️ Tools Used
- Python (Pandas, NumPy)
- Scikit-learn (Logistic Regression, train_test_split)
- Google Colab

## 📂 Files
- `titanic_ml_prediction.py` - Complete ML code
- `train.csv` - Dataset

## 🚀 How to Run
```bash
python titanic_ml_prediction.py
