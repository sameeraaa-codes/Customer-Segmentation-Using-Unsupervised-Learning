# 🛒 Customer Segmentation using Unsupervised Machine Learning

## 📌 Project Overview

Customer segmentation is an essential business strategy that helps organizations understand customer behavior and create personalized marketing campaigns. This project uses **Unsupervised Machine Learning** techniques to group customers based on their demographics, income, and purchasing patterns.

The project involves data preprocessing, feature engineering, dimensionality reduction using PCA, and customer segmentation using **K-Means** and **Agglomerative Clustering** algorithms.

---

## 🎯 Objectives

- Clean and preprocess customer data
- Perform feature engineering
- Analyze customer purchasing behavior
- Reduce dimensionality using Principal Component Analysis (PCA)
- Determine the optimal number of clusters
- Compare K-Means and Agglomerative Clustering
- Interpret customer segments for business insights

---

## 📂 Dataset

The dataset contains customer demographic and purchasing information, including:

- Income
- Education
- Marital Status
- Year of Birth
- Product Spending
- Number of Children
- Customer Joining Date
- Campaign Response
- Recency

---

## ⚙️ Project Workflow

```
Customer Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
One-Hot Encoding
        │
        ▼
Feature Scaling
        │
        ▼
Principal Component Analysis (PCA)
        │
        ▼
Optimal Cluster Selection
(Elbow Method & Silhouette Score)
        │
        ▼
Customer Segmentation
(K-Means & Agglomerative Clustering)
        │
        ▼
Cluster Analysis & Visualization
```

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Kneed
- Jupyter Notebook

---

## 🔍 Data Preprocessing

- Handled missing values
- Removed outliers
- Feature engineering
- Converted date columns
- Created:
  - Age
  - Customer Tenure
  - Total Spending
  - Total Children
- One-Hot Encoding of categorical features
- Feature Standardization

---

## 📉 Dimensionality Reduction

Principal Component Analysis (PCA) was used to reduce the dimensionality of the dataset while preserving maximum variance. The transformed data was visualized using a **3D PCA projection**.

---

## 🤖 Machine Learning Models

### K-Means Clustering

- Elbow Method for selecting optimal K
- Silhouette Score Evaluation
- Cluster Visualization

### Agglomerative Clustering

- Ward Linkage
- Hierarchical Customer Segmentation

---

## 📊 Visualizations

The notebook includes the following visualizations:

- Pair Plot
- Correlation Heatmap
- PCA 3D Projection
- Elbow Curve
- Silhouette Score Curve
- Cluster Distribution
- Income vs Total Spending
- Cluster Summary

---

## 📈 Results

The customers were successfully segmented into **four distinct clusters** based on demographic characteristics and spending behaviour.

The identified customer groups can help businesses:

- Design targeted marketing campaigns
- Improve customer retention
- Understand purchasing patterns
- Personalize product recommendations
- Support data-driven business decisions

---

## 📁 Project Structure

```
Customer-Segmentation-Using-Unsupervised-Learning
│
├── smartcart.ipynb
├── smartcart_customers.csv
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/sameeraaa-codes/Customer-Segmentation-Using-Unsupervised-Learning.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
smartcart.ipynb
```

Run all cells sequentially.

---

## 📚 Concepts Demonstrated

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Cleaning
- One-Hot Encoding
- Standardization
- Principal Component Analysis (PCA)
- K-Means Clustering
- Agglomerative Clustering
- Elbow Method
- Silhouette Score
- Cluster Interpretation

---

## 👩‍💻 Author

**Sameera**

GitHub: https://github.com/sameeraaa-codes

---

⭐ **If you found this project helpful, consider giving it a star!**