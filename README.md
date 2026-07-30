# data-collection-and-cleaning
An end-to-end Machine Learning pipeline demonstrating robust data collection, data cleaning, and real-time inference serving via a Flask API for loan approval prediction

# 📘 Enterprise Data Pipeline: Collection, Cleaning, and Serving

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

## 📌 Overview
In real-world Machine Learning systems, 80% of our engineering effort goes into data collection and cleaning, while only 20% is dedicated to model training. A strong model trained on poor data will fail confidently in production. 

This repository establishes the foundational pipeline for gathering raw observations, preprocessing features, and serving a pre-trained ML classifier via an Application Programming Interface (API). 

---

## 🏗️ 1. Data Collection Architecture

Data collection is the process of gathering raw observations from multiple sources that later become features for our models. 

### Open Data Portals
* Open data portals provide publicly available datasets from governments, research bodies, and organizations.
* These datasets are mostly structured (CSV, JSON), well-documented, and legally safe to use.
* They are ideal for prototyping and benchmarking, but are generally not customized to business needs or production-ready by default.

### API-Based Data Collection & Serving
APIs act as the interface between clients and our server-side code. We utilize Flask, a Python web framework, to handle HTTP requests.

* **GET Requests:** Used to fetch data from the server.
* **POST Requests:** Used to upload or send data payloads to the server.
* **Health Check Endpoint:** We implemented a `/ping` route that accepts GET requests to confirm the server is responsive.
* **Inference Endpoint:** We implemented a `/predict` route that accepts POST requests containing a JSON payload.
* The prediction endpoint parses categorical and numerical features (e.g., Gender, Married, Credit_History, ApplicantIncome, LoanAmount) to serve real-time loan approval statuses.
* The model is loaded into memory using the `pickle` library from our artifact registry.

---

## 🧹 2. Data Engineering & Cleaning

Data cleaning is not janitor work; it is core model engineering. We treat missing data as actionable information.

### Handling Missing Values
* When missing percentages are small, dropping rows is a viable strategy.
* For structured imputation, we utilize Mean for symmetric distributions, Median for skewed distributions, and Mode for categorical data.
* Missing values can also be handled using domain-specific business logic.
* **🚨 Critical Security Note:** Never calculate imputation values from test data, as this introduces data leakage.

### Categorical Encoding
Models require numerical representations.
* **Label Encoding:** Applied strictly to ordered (ordinal) categories.
* **One-Hot Encoding:** Applied to nominal categories to prevent the model from inferring a false mathematical hierarchy. We leverage `pandas.get_dummies()` for robust implementation.

### Outlier Detection
Outliers are extreme values that can significantly distort model weights, yet they often represent highly valuable business events (like fraud).
* We identify outliers using the Interquartile Range (IQR) method, calculating the lower and upper bounds dynamically.
* Based on the context, outliers are removed if they are data errors, capped if the model is highly sensitive, or retained if they represent rare but valid anomalies.

---

## 🚀 3. End-to-End Pipeline Philosophy

Our architectural flow follows a strict hierarchy: **Data Collection → Data Cleaning → Feature Engineering → Model Training**.

**Final Takeaways for the ML Engineering Team:**
* Context drives all data cleaning decisions.
* A simple model paired with highly engineered, clean data consistently outperforms a complex model fed with dirty data.
* Deep business understanding must override blind automation in preprocessing pipelines.

---

## 🤝 Contributing

Contributions to improve the examples, add new functions or methods, or fix typos are always welcome. Please feel free to open an issue or submit a pull request!

---

## Connect with me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhay-kumar-sharma-a22a94171)
