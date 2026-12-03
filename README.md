# titanic-survival-prediction
Titanic Survival Prediction using Machine Learning – Data preprocessing, feature engineering, model comparison, hyperparameter tuning and Kaggle submission.

# 🚢 Titanic Survival Prediction – Machine Learning

## 📌 Project Overview

This project focuses on predicting whether a passenger survived the Titanic disaster using Machine Learning classification algorithms.

The project involves data preprocessing, exploratory data analysis, feature engineering, model training, performance evaluation, hyperparameter tuning, and Kaggle submission.

**Kaggle Competition:** Titanic – Machine Learning from Disaster

## 🎯 Objectives

- Predict passenger survival using machine learning.
- Perform data cleaning and preprocessing.
- Explore passenger characteristics through data analysis.
- Engineer meaningful features.
- Compare multiple classification algorithms.
- Optimize model performance through hyperparameter tuning.
- Generate predictions for unseen passenger data.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Kaggle

## 📂 Project Workflow

1. Data Collection and Exploration
2. Data Cleaning and Missing Value Handling
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Train-Validation Split
6. Machine Learning Model Development
7. Model Comparison
8. 5-Fold Cross-Validation
9. Hyperparameter Tuning
10. Feature Importance Analysis
11. Final Prediction and Kaggle Submission

## 🤖 Machine Learning Algorithms

Three classification algorithms were implemented and compared:

| Algorithm | Validation Accuracy |
|---|---:|
| Logistic Regression | 80.45% |
| Random Forest | 81.01% |
| Gradient Boosting | 80.45% |

Random Forest achieved the highest validation accuracy in the initial comparison.

## 📊 Model Evaluation

Initial 5-fold cross-validation results:

| Model | Mean Accuracy | Mean F1 |
|---|---:|---:|
| Logistic Regression | 79.91% | 0.729 |
| Random Forest | 83.61% | 0.764 |
| Gradient Boosting | 83.39% | 0.759 |

Random Forest was selected as the strongest overall candidate based on these initial cross-validation results.

## ⚙️ Hyperparameter Tuning

RandomizedSearchCV was used to optimize the Random Forest classifier.

Best parameters obtained:

- n_estimators: 400
- max_depth: 8
- min_samples_split: 10
- min_samples_leaf: 4
- max_features: log2

Best cross-validation F1-score: 0.7603

Tuned model validation accuracy: 78.77%.

## 🔍 Feature Importance

The Random Forest feature importance analysis identified the following influential features:

| Feature | Importance |
|---|---:|
| Sex | 40.23% |
| Fare | 19.98% |
| Age | 14.02% |
| Pclass | 11.43% |
| FamilySize | 5.65% |
| Embarked | 3.27% |

Sex was the most influential feature in the trained model.

## 🏆 Kaggle Competition Results

- Competition: Titanic – Machine Learning from Disaster
- Public leaderboard score: **0.75837**
- Leaderboard position: **9,979**
- Test passengers predicted: 418
- Predicted survivors: 163
- Predicted non-survivors: 255

Note: Kaggle leaderboard performance is reported separately from local validation accuracy.

## 📁 Repository Structure

```text
titanic-survival-prediction/
│
├── README.md
├── Titanic_Survival.ipynb
├── requirements.txt
├── .gitignore
├── images/
└── results/
```

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/titanic-survival-prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd titanic-survival-prediction
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Download the Titanic dataset from Kaggle.

5. Open the notebook:

   ```bash
   jupyter notebook Titanic_Survival.ipynb
   ```

6. Run the notebook cells to reproduce the analysis and predictions.

## 📚 Dataset

Dataset: [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic)

The dataset contains passenger information such as age, sex, passenger class, fare, family relationships, and embarkation port.

## 🔮 Future Improvements

- Advanced feature engineering.
- Ensemble learning.
- Improved model generalization.
- Additional classification algorithms.
- Model deployment using Flask or Streamlit.

## 👨‍💻 Author

**YOUR NAME**

GitHub: https://github.com/YOUR_USERNAME

---

⭐ If you find this project useful, consider giving the repository a star!
