
# 🚢 Titanic Survival Prediction

A Machine Learning classification project that predicts whether a passenger survived the Titanic disaster using passenger-related information.

This project implements and compares four supervised Machine Learning algorithms using Scikit-learn.

## 📌 Project Overview

The objective of this project is to build classification models that predict passenger survival based on features such as passenger class, gender, age, number of siblings or spouses aboard, number of parents or children aboard, fare, and port of embarkation.

The project focuses on understanding the complete Machine Learning workflow, including data exploration, preprocessing, model training, and evaluation.

## 🎯 Problem Statement

Predict whether a Titanic passenger survived (1) or did not survive (0) using passenger information.

This is a **Supervised Binary Classification** problem.

## 📊 Dataset

- **Source:** OpenML Titanic Dataset
- **Access:** Retrieved using `fetch_openml()` from Scikit-learn
- **Target Variable:** `survived`
- **Selected Features:**
  - `pclass` – Passenger class
  - `sex` – Gender
  - `age` – Passenger age
  - `sibsp` – Number of siblings/spouses aboard
  - `parch` – Number of parents/children aboard
  - `fare` – Ticket fare
  - `embarked` – Port of embarkation

The dataset is fetched directly when the notebook runs. It is not stored as a separate CSV in this repository.

## 🔍 Exploratory Data Analysis

The project includes:

- Dataset overview and statistical summary
- Missing value analysis
- Passenger survival distribution
- Survival distribution by gender
- Numerical feature correlation heatmap

### Visualizations

![Survival Distribution](Titanic%20survival%20prediction/images/survival_distribution.png)

![Survival by Gender](Titanic%20survival%20prediction/images/survival_by_gender.png)

![Correlation Heatmap](Titanic%20survival%20prediction/images/correlation_heatmap.png)

![Model Comparison](Titanic%20survival%20prediction/images/model_comparison.png)

## ⚙️ Data Preprocessing

The following preprocessing techniques are implemented using Scikit-learn pipelines:

### Numerical Features
- Missing values handled using median imputation.
- Features scaled using StandardScaler.

### Categorical Features
- Missing values handled using most frequent imputation.
- Categorical variables encoded using OneHotEncoder.

A ColumnTransformer combines both preprocessing pipelines.

## 🤖 Machine Learning Algorithms

Four classification algorithms are implemented:

1. K-Nearest Neighbors (KNN)
2. Gaussian Naive Bayes
3. Logistic Regression
4. Support Vector Machine (SVM)

The dataset is divided into training and testing sets using an 80:20 split, with stratification and `random_state=42`.

## 📈 Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

### Model Comparison Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| SVM | 83.97% | 82.22% | 74.00% | 77.89% |
| Logistic Regression | 80.92% | 77.17% | 71.00% | 73.96% |
| KNN | 79.77% | 72.82% | 75.00% | 73.89% |
| Naive Bayes | 79.39% | 71.70% | 76.00% | 73.79% |

**Best Performing Model:** Support Vector Machine (SVM), with 83.97% test accuracy.

![Model Comparison](images/model_comparison.png)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook
- Git and GitHub

## 📁 Project Structure

```text
Titanic-Survival-Prediction/
│
├── notebooks/
│   └── Titanic_Survival_Prediction.ipynb
│
├── images/
│   ├── survival_distribution.png
│   ├── survival_by_gender.png
│   ├── correlation_heatmap.png
│   └── model_comparison.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## 🚀 How to Run This Project
[Open the Titanic Jupyter Notebook](Titanic%20survival%20prediction/notebooks/titanic_survival_prediction.ipynb)

1. Clone the repository:

   ```bash
   git clone https://github.com/vanshikadalal1609/Titanic-Survival-Prediction.git
   ```

2. Navigate to the project folder:

   ```bash
   cd Titanic-Survival-Prediction
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook in Jupyter Notebook or Google Colab.

5. Run all cells from top to bottom.

An internet connection is required to fetch the dataset from OpenML.

## 💡 Key Learnings

- Understanding supervised Machine Learning.
- Handling missing values.
- Feature selection and preprocessing.
- Building Scikit-learn pipelines.
- Implementing classification algorithms.
- Evaluating models using classification metrics.
- Comparing model performance.

## 🔮 Future Improvements

- Hyperparameter tuning.
- Cross-validation.
- Feature engineering.
- Model optimization.
- Model deployment using Streamlit.

## 👩‍💻 Author

**[Vanshika Dalal]**

GitHub: [https://github.com/vanshikadalal1609](https://github.com/vanshikadalal1609)

---

⭐ If you find this project useful, feel free to explore the notebook and its implementation.
