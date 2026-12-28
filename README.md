# Telecom-Customer-Segmentation
A Machine Learning-based Telecom Customer Segmentation web application using K-Means Clustering and StandardScaler to group customers based on usage patterns, billing information, and customer behaviour. Built with Python, React, Vite, and Tailwind CSS.
# 📊 Telecom Customer Segmentation

## 📌 Project Overview

Telecom Customer Segmentation is a Machine Learning project that groups telecom customers into different segments based on their usage patterns, billing information, and customer behaviour.

This project uses the **K-Means Clustering algorithm** to identify customer groups and understand their similarities.

The application provides an interactive web interface where users can explore the dataset, enter customer details, view predicted segments, and analyse machine learning results.

## 🎯 Objectives

- To analyse telecom customer data.
- To group customers based on their usage behaviour.
- To apply K-Means Clustering for customer segmentation.
- To understand customer usage and billing patterns.
- To visualise clustering results.
- To predict the customer segment using input details.

## 🛠️ Technologies Used

**Programming Languages**
- Python
- JavaScript

**Machine Learning**
- Scikit-learn
- Pandas
- NumPy
- K-Means Clustering
- StandardScaler

**Frontend Development**
- React.js
- Vite
- Tailwind CSS
- HTML
- CSS

## 🤖 Machine Learning Algorithm

This project uses the **K-Means Clustering Algorithm**, an unsupervised machine learning algorithm.

K-Means divides customers into 4 different clusters based on similarities in their data.

### Features Used

The following six features are used for customer segmentation:

1. Tenure Months – Number of months the customer has used the service.
2. Monthly Charge – Monthly billing amount.
3. Total Charge – Total amount billed to the customer.
4. Data Usage (GB) – Amount of internet data used.
5. Call Minutes – Total call minutes used.
6. Support Calls – Number of customer support calls.

### Model Configuration

- Algorithm: K-Means Clustering
- Number of Clusters: 4
- Scaling Technique: StandardScaler
- Random State: 42
- N_init: 10
- Evaluation Metric: Silhouette Score

## 📂 Project Structure

```text
Telecom-Customer-Segmentation/
│
├── ml/
│   ├── telecom_customers.csv
│   └── train.py
│
├── public/
│   └── telecom_customers.csv
│
├── src/
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Dataset.jsx
│   │   ├── Segmentation.jsx
│   │   └── Results.jsx
│   │
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   ├── model.json
│   └── predict.js
│
├── index.html
├── package.json
├── tailwind.config.js
├── vite.config.js
├── netlify.toml
└── README.md
```

## ⚙️ Project Features

### 1. Home Page
Provides an overview of telecom customer segmentation, the machine learning approach, and model evaluation.

### 2. Dataset Page
Displays the customer dataset, feature descriptions, statistical information, and sample customer records. Users can also download the CSV dataset.

### 3. Customer Segmentation
Allows users to enter customer details and predicts the corresponding customer segment.

### 4. Model Results
Displays the silhouette score, number of customers in each segment, cluster visualisation, and cluster centres.

## 📈 Model Results

The K-Means model is trained using 400 customer records.

| Evaluation | Result |
|---|---:|
| Total Customers | 400 |
| Number of Clusters | 4 |
| Silhouette Score | 0.1653 |
| Segment 0 | 95 customers |
| Segment 1 | 113 customers |
| Segment 2 | 96 customers |
| Segment 3 | 96 customers |

The silhouette score indicates that the customer groups have some overlap.

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd Telecom-Customer-Segmentation
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Run the Application

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

### Step 5: Build the Project

```bash
npm run build
```

## 🐍 Model Training

To retrain the machine learning model, install the required Python libraries:

```bash
pip install pandas scikit-learn numpy
```

Run the training script:

```bash
python ml/train.py
```

This generates the updated model information in `src/model.json`.

## 🌟 Applications

- Telecom customer analysis
- Customer behaviour analysis
- Customer segmentation
- Marketing strategy development
- Understanding customer usage patterns
- Customer service analysis

## 🔮 Future Enhancements

- Improve clustering performance.
- Add more customer features.
- Develop advanced customer analytics.
- Add interactive visualisations.
- Explore additional clustering algorithms.

## 📝 Conclusion

The Telecom Customer Segmentation project demonstrates how Machine Learning can be used to analyse telecom customer data and group customers based on similar characteristics.

By using K-Means Clustering, the project identifies four customer segments and provides an interactive platform to explore customer data and segmentation results.

## 👩‍💻 Author

**Arfeena Farheen**

BCA Final Year Student

