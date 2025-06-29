# Fraud Detection Transactions Project 

## **1. Introduction**

This project demonstrates **end-to-end fraud detection** using a Random Forest classifier combined with SMOTE to handle class imbalance. It covers data simulation, preprocessing, model building, hyperparameter tuning, evaluation, and actionable insights for real-world deployment.

---

## **2. Problem Context**
Fraud detection is crucial in financial transactions to reduce losses. Often, fraudulent transactions are rare compared to genuine ones, leading to **class imbalance**, which can mislead models into predicting only the majority class. Here, we:
- Simulate a realistic transaction dataset.
- Handle imbalance using SMOTE.
- Train a Random Forest classifier.
- Evaluate performance with metrics useful in fraud detection (Confusion Matrix, ROC, AUC).

---

## **3. Step-by-Step Pipeline**

### **3.1 Install and Load Libraries**
We install essential R packages:

- **tidyverse:** For data manipulation.
- **caTools:** For train-test splitting.
- **caret:** For model building and tuning.
- **smotefamily:** For SMOTE balancing.
- **randomForest:** For classification model.

### **3.2 Data Simulation**
We generate a synthetic dataset with:
- **1000 transactions**
- Features: `amount`, `location`, `time`
- Target: `is_fraud` with fraud logic (amount > 8000 in off hours or random noise).

This simulates realistic fraud patterns for training.

### **3.3 Data Splitting**
We split data into **70% training** and **30% testing** to evaluate generalisation performance.

### **3.4 Handling Class Imbalance (SMOTE)**
Fraud cases are rare (minority class). SMOTE (Synthetic Minority Oversampling Technique) generates synthetic minority samples to balance the dataset, preventing the model from ignoring fraud cases.

### **3.5 Building Random Forest Model**
We train an initial Random Forest classifier with 100 trees to:
- Capture non-linear relationships.
- Provide feature importance for business insights.

### **3.6 Hyperparameter Tuning**
Using **caret’s train()** function, we tune the model with cross-validation to select the best `mtry` parameter (number of variables considered at each split) for optimal accuracy.

### **3.7 Model Evaluation**
We evaluate the tuned model on the test set using:
- **Confusion Matrix:** Precision, Recall, F1-score.
- **ROC Curve and AUC:** Discrimination capability between fraud and non-fraud.

### **3.8 Variable Importance Plot**
Understanding feature influence helps identify risk drivers (e.g. high transaction amount and night time).

### **3.9 Generating Final Predictions**
We generate class predictions and fraud probabilities for each test transaction and export them to a CSV for business investigation.

### **3.10 Analysing Top Risk Transactions**
Finally, we extract top 10 transactions with highest predicted fraud probability for priority investigation, enabling actionable risk-based decisions.

---

## **4. Business Impact Summary**

✅ **Balanced dataset** prevents biased models.  
✅ **Random Forest model** captures complex fraud patterns.  
✅ **Evaluation metrics (AUC, Confusion Matrix)** measure model performance realistically.  
✅ **Exported risk-ranked transactions** assist operations in prioritising investigations.

---

## **5. Next Actions for Deployment**
- Integrate with live transaction streams.
- Automate retraining pipelines weekly.
- Set probability thresholds based on operational risk appetite.
- Monitor model drift and recalibrate regularly.

---

Prepared by: *Alekya Dakarapu*  


---