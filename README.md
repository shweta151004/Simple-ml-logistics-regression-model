# 🎓 Placement Prediction using Logistic Regression

A Machine Learning project that predicts whether a student will be placed based on their **CGPA** and **IQ** using the **Logistic Regression** algorithm.

---

## 📌 Project Overview

This project demonstrates the complete machine learning workflow:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature selection
- Data scaling
- Train-test split
- Logistic Regression model training
- Model evaluation
- Decision boundary visualization
- Model serialization for deployment

The notebook is beginner-friendly and helps understand how a classification model is built from scratch.

---

## 📂 Project Structure

```
├── logistic_regression.ipynb   # Jupyter Notebook
├── placement.csv               # Dataset
├── model.pkl                   # Saved trained model
└── README.md                   # Project documentation
```

---

## 📊 Dataset

The dataset contains information about students including:

- **CGPA**
- **IQ**
- **Placement Status** (Target Variable)

Target:

- 1 → Placed
- 0 → Not Placed

---

## 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- MLxtend
- Pickle

---

## 🚀 Workflow

### 1. Import Libraries

- NumPy
- Pandas

### 2. Load Dataset

Read the placement dataset using Pandas.

### 3. Data Preprocessing

- Remove unnecessary columns
- Check dataset information
- Separate features and target variable

### 4. Exploratory Data Analysis

Visualize the dataset using a scatter plot.

### 5. Feature Selection

Input Features:

- CGPA
- IQ

Output:

- Placement

### 6. Train-Test Split

Split the dataset into training and testing sets.

### 7. Feature Scaling

Standardize the features using **StandardScaler**.

### 8. Model Training

Train a **Logistic Regression** classifier.

### 9. Model Evaluation

Evaluate the model using **Accuracy Score**.

### 10. Decision Boundary

Visualize the classification regions using **MLxtend**.

### 11. Save Model

Save the trained model using **Pickle** for future deployment.

---

## 📈 Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised classification algorithm used to predict binary outcomes.

In this project, it predicts whether a student gets placed based on academic performance.

---

## 📷 Visualization

The notebook includes:

- Scatter Plot of CGPA vs IQ
- Decision Boundary Visualization

These plots help understand how Logistic Regression separates the two classes.

---

## ▶️ How to Run

### Clone the repository

```bash
git clone https://github.com/yourusername/placement-prediction.git
```

### Install dependencies

```bash
pip install numpy pandas matplotlib scikit-learn mlxtend
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
logistic_regression.ipynb
```

Run all cells.

---

## 💾 Model Saving

The trained model is saved as

```
model.pkl
```

You can later load it using:

```python
import pickle

model = pickle.load(open("model.pkl", "rb"))
```

---

## 📌 Future Improvements

- Add more student features
- Hyperparameter tuning
- Cross-validation
- Deploy using Flask/FastAPI
- Build a Streamlit web application
- Improve model performance with additional algorithms

---

## 📚 Learning Outcomes

Through this project, you will learn:

- Data preprocessing
- Feature scaling
- Binary classification
- Logistic Regression
- Model evaluation
- Decision boundary visualization
- Model serialization using Pickle

---

## 👩‍💻 Author

**Shweta Sharma**

B.Tech Electronics & Communication Engineering (ECE)

Pandit Deendayal Energy University (PDEU)

Interested in Machine Learning, AI, Data Analytics, and Software Development.

---
