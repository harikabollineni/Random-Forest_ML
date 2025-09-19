# Random-Forest_ML

Breast Cancer Classification using Random Forest

This project applies a "Random Forest Classifier" to the [Breast Cancer Wisconsin (Diagnostic) Dataset](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data).  
The goal is to classify whether a tumor is **Malignant (M)** or **Benign (B)** based on diagnostic features.

---

Project Overview
- Load and explore the dataset with **Pandas**
- Perform **feature selection** by dropping less relevant columns
- Visualize correlations using **Seaborn heatmap**
- Train/Test split (70% - 30%)
- Build a **Random Forest Classifier**
- Evaluate the model using:
  - Accuracy
  - Confusion Matrix
  - F1 Score

---

Dataset
- Source: UCI Machine Learning Repository / Kaggle  
- **Target Column**: `diagnosis` → (M = Malignant, B = Benign)  
- **Dropped Columns**:
  - `id`, `Unnamed: 32` (not useful for prediction)
  - Highly correlated features (e.g., `radius_mean`, `perimeter_mean`)

---

Visualizations
- **Correlation Heatmap** to identify feature importance  
- **Confusion Matrix** to evaluate model predictions  

---

Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn (train_test_split, RandomForestClassifier, metrics)

---

Results
- **Model**: Random Forest Classifier  
- **Accuracy**: ~`XX%` (fill in your result from `print('Accuracy is: ', ac)`)  
- **Confusion Matrix**: Shows classification performance on benign vs malignant samples.

---

How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/yourusername/RandomForest-ML.git
   cd RandomForest-ML
