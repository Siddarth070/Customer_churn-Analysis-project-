# Customer Churn Analysis & Prediction using Keras

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. Churn occurs when customers stop using a company’s services and move to competitors.

This project focuses on:

* Exploratory Data Analysis (EDA)
* Data Cleaning & Preprocessing
* Customer Churn Visualization
* Building Deep Learning Models using Keras
* Predicting whether a customer will churn or not

The goal of this project is to help telecom companies identify customers who are likely to leave so they can take preventive actions and improve customer retention.

---

# 📊 Dataset Information

Dataset used:

* IBM Telco Customer Churn Dataset

Dataset contains customer-related information such as:

* Gender
* Tenure
* Monthly Charges
* Total Charges
* Internet Service
* Payment Method
* Contract Type
* Churn Status

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow
* Keras
* Jupyter Notebook

---

# 📂 Project Workflow

## 1️⃣ Data Cleaning

* Handling missing values
* Converting data types
* Removing duplicates
* Encoding categorical variables
* Feature scaling using StandardScaler

---

## 2️⃣ Exploratory Data Analysis (EDA)

Performed analysis to understand:

* Churn distribution
* Customer demographics
* Internet service usage
* Payment methods
* Relationship between tenure and churn
* Monthly charges vs churn

Visualizations used:

* Pie Charts
* Bar Plots
* Histograms
* Boxplots
* Heatmaps

---

## 3️⃣ Model Building using Keras

### Model 1

Built a basic Sequential Neural Network using:

* Tenure as feature
* Churn as target

Architecture:

* Input Layer → 12 neurons (ReLU)
* Hidden Layer → 8 neurons (ReLU)
* Output Layer → 1 neuron (Sigmoid)

---

### Model 2

Built an improved model using Dropout Layers to reduce overfitting.

Additional Layers:

* Dropout(0.3)
* Dropout(0.2)

---

### Model 3

Built a multi-feature model using:

* Tenure
* Monthly Charges
* Total Charges

This model provided better churn prediction performance.

---

# 🧠 Deep Learning Concepts Used

* Artificial Neural Networks (ANN)
* Sequential Model
* Dense Layers
* ReLU Activation
* Sigmoid Activation
* Adam Optimizer
* Binary Crossentropy Loss
* Dropout Regularization
* Backpropagation

---

# 📈 Model Evaluation

The models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Accuracy vs Epoch Graphs

Final model achieved approximately:

# ✅ 80% Accuracy

---

# 📷 Sample Outputs

## Accuracy vs Epochs

* Training Accuracy
* Validation Accuracy

## Confusion Matrix

Used to evaluate:

* True Positives
* True Negatives
* False Positives
* False Negatives

---

# 📌 Key Insights

* Customers with low tenure are more likely to churn.
* High monthly charges increase churn probability.
* Long-term customers are more loyal.
* Dropout layers helped reduce overfitting.
* Using multiple features improved model performance.

---

# 🚀 Future Improvements

Possible future enhancements:

* Hyperparameter tuning
* SMOTE for handling imbalanced data
* More advanced deep learning architectures
* XGBoost / Random Forest comparison
* Deployment using Flask or Streamlit

---

# ▶️ How to Run the Project

## Clone Repository

```bash
git clone https://github.com/Siddarth070/Customer_churn-Analysis-project-.git
```

---

## Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

---

## Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

# 📚 Learning Outcomes

Through this project, I learned:

* Data preprocessing techniques
* Exploratory Data Analysis
* Neural Networks using Keras
* Model evaluation methods
* Overfitting and Dropout handling
* Customer churn prediction strategies

---

# 👨‍💻 Author

Siddharth Agrawal
