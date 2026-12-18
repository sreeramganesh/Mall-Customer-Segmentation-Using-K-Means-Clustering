# 🛍️ Mall Customer Segmentation Using K-Means Clustering

An interactive Machine Learning application that segments mall customers into five distinct groups based on their age, annual income, and spending score. Built using Python, Scikit-learn, and Streamlit, this project helps understand customer behaviour through unsupervised learning and data visualization.

## 📌 Project Overview

Customer segmentation is an important technique in marketing and business analytics. It helps businesses understand different customer groups and develop targeted marketing strategies.

This project implements **K-Means Clustering**, an unsupervised Machine Learning algorithm, to identify customer segments based on purchasing behaviour and financial characteristics.

The project also includes an interactive Streamlit application that allows users to explore customer segments and predict the cluster of new customers.

## 🎯 Project Objectives

- Analyze customer demographics and spending behaviour.
- Identify meaningful customer segments using K-Means.
- Explore relationships between age, income, and spending score.
- Visualize customer clusters.
- Predict customer segments using a trained model.
- Develop an interactive web application using Streamlit.

## 📊 Dataset Information

**Dataset:** Mall Customers Dataset

- Total Records: 200
- Total Features: 5

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands |
| Spending Score (1-100) | Spending behaviour score |

### Features Used for Clustering

1. Age
2. Annual Income (k$)
3. Spending Score (1-100)

## 🤖 Machine Learning Approach

**Algorithm:** K-Means Clustering

The project uses K-Means to divide customers into five clusters.

### Model Configuration

- Algorithm: K-Means
- Number of Clusters: 5
- Initialization: K-Means++
- Random State: 42
- Number of Initializations: 10
- Scaling Technique: StandardScaler

### Workflow

1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Feature Selection
5. Feature Scaling
6. Optimal Cluster Selection
7. K-Means Model Training
8. Cluster Visualization
9. Model Evaluation and Comparison
10. Streamlit Application Development

## 📈 Exploratory Data Analysis

The project includes the following visualizations:

- Age Distribution
- Annual Income Distribution
- Spending Score Distribution
- Gender Distribution
- Customer Feature Correlation
- Age vs Annual Income
- Annual Income vs Spending Score
- Pair Plot Analysis
- Elbow Method
- Hierarchical Clustering Dendrogram
- Customer Cluster Visualization

## ✨ Application Features

The Streamlit application provides:

- **Overview Dashboard:** Displays customer statistics and cluster distribution.
- **Customer Segmentation:** Predicts the cluster for an individual customer.
- **CSV Batch Prediction:** Upload customer datasets and generate cluster predictions.
- **Dataset Exploration:** Explore customer records and cluster profiles.
- **Data Visualization:** Interactive insights into customer groups.
- **Download Predictions:** Export predicted customer segments as CSV.
- **Model Information:** Displays algorithm and model configuration.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| Algorithm | K-Means Clustering |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib |
| Model Persistence | Joblib |
| Web Application | Streamlit |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
Mall-Customer-Segmentation/
│
├── app.py
│
├── data/
│   └── Mall_Customers.csv
│
├── models/
│   ├── best_kmeans_model.pkl
│   └── scaler.pkl
│
├── output/
│   ├── model_comparison/
│   └── visualizations/
│
├── Mall_Customer_Segmentation.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sreeramganesh/Mall-Customer-Segmentation-Using-K-Means-Clustering.git
```

### 2. Navigate to the Project Directory

```bash
cd Mall-Customer-Segmentation-Using-K-Means-Clustering
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🚀 Deployment

This application can be deployed using **Streamlit Community Cloud**.

1. Push the project to GitHub.
2. Open Streamlit Community Cloud.
3. Connect your GitHub account.
4. Select the project repository.
5. Choose `app.py` as the main application file.
6. Click Deploy.

## 🔮 Future Enhancements

- Add more customer behavioural features.
- Improve cluster interpretation and profiling.
- Develop advanced customer recommendation systems.
- Integrate interactive Plotly visualizations.
- Explore alternative clustering algorithms.
- Build a customer analytics dashboard.

## 👨‍💻 Author

**Sreeram Ganesh S**

B.Tech Information Technology  
Saranathan College of Engineering

**GitHub:** https://github.com/sreeramganesh

---

⭐ If you find this project useful, consider giving it a star!
