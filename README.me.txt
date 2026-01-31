# Task 10: KNN – Handwritten Digit Classification

## 📌 Project Overview
This project implements **K-Nearest Neighbors (KNN)** to classify handwritten digits using the **Sklearn Digits dataset**.  
The goal is to understand distance-based classification, feature scaling, and K-value tuning.

---

## 📊 Dataset
- **Source:** `sklearn.datasets.load_digits()`
- **Description:**  
  - 1,797 grayscale images  
  - Each image is of size **8×8 pixels**
  - Target labels range from **0 to 9**

---

## 🛠️ Tools & Libraries Used
- Python  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## ⚙️ Workflow
1. Load digits dataset and inspect shape of features and labels  
2. Visualize sample digit images  
3. Split data into training and testing sets  
4. Apply **StandardScaler** for feature scaling  
5. Train KNN model with **K = 3**  
6. Evaluate accuracy  
7. Train model for multiple K values (3, 5, 7, 9)  
8. Plot **Accuracy vs K**  
9. Generate **Confusion Matrix**  
10. Display test images with predicted labels  

---

## 📈 Results
- Optimal K value selected based on accuracy
- Confusion matrix used to analyze misclassifications
- Accuracy vs K plot shows performance trend

---

## 📦 Deliverables
- ✔ Jupyter Notebook  
- ✔ Accuracy vs K plot  
- ✔ Confusion Matrix  

All deliverables are included **inside the notebook**.

---

## 🧠 Key Learnings
- Importance of feature scaling in distance-based models  
- Effect of K value on model performance  
- How KNN differs from parametric models  

---

## 📁 Repository Structure
