# Deep Neural Networks  
**Comparing Logistic Regression (Baseline) and Multi-Layer Perceptron (MLP)**

## 📌 Overview
The project implements both a **baseline logistic regression model** and a **multi-layer perceptron (MLP)** from scratch, without using high-level ML libraries, and compares their performance on a fraud detection dataset.

---

## 📊 Dataset
- **Name:** credit_card_fraud_synthetic.csv  
- **Source:** User-provided synthetic dataset  
- **Samples:** 5000  
- **Features:** 9 (excluding target)  
- **Target:** `Is_Fraudulent` (binary classification)  
- **Primary Metric:** Recall (chosen because missing fraudulent transactions is more costly than false positives)

---

## ⚙️ Implementation
- **Baseline Model:** Logistic Regression from scratch  
  - Gradient descent optimization  
  - Sigmoid activation  
  - Loss tracked per iteration  

- **Multi-Layer Perceptron (MLP):**  
  - Architecture: `[9, 16, 8, 1]`  
  - ReLU activation for hidden layers  
  - Sigmoid activation for output  
  - Forward & backward propagation implemented manually  

---

## 📷 Visualizations
- Training loss curves (Baseline vs MLP)  
- Performance comparison bar chart  
- Confusion matrices  

