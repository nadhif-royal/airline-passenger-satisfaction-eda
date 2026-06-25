# ✈️ Airline Passenger Satisfaction: EDA & ML Preprocessing Pipeline

## 📌 Project Overview

In this project, I acted as a **Lead Data Analyst** for an airline company facing a decline in customer satisfaction. The objective is to investigate the "Airline Passenger Satisfaction" dataset to uncover hidden patterns, identify key factors driving customer sentiment, and engineer a Machine Learning-ready dataset for future predictive modeling.

This repository contains an end-to-end pipeline, emphasizing the critical link between Exploratory Data Analysis (EDA) findings and strategic data preprocessing decisions.

**Program:** Google Developer Groups on Campus (GDGoC) Universitas Brawijaya 2026 - Machine Learning Study Jam (Chapter 2 Challenge).
**Achievement:** 100/100.

## 🎯 Core Missions & Workflow

The project is executed in three main phases:

1. **Preprocessing Stage 1 (Data Cleaning):**
* Removal of redundant noise variables (`Unnamed: 0`, `id`).
* Standardization of column names to *snake_case* format for coding consistency.


2. **Exploratory Data Analysis (EDA):**
* Visualizing satisfaction distribution as the baseline target.
* Analyzing the impact of Flight Class and Type of Travel on customer sentiment.
* Investigating digital facility ratings (Inflight Wi-Fi).
* Validating outliers in numerical features (Flight Distance).
* Checking for multicollinearity between numerical features via Heatmaps.


3. **EDA-Driven Preprocessing (Stage 2):**
* Translating visual insights into concrete data engineering actions (Handling Multicollinearity, Encoding, and Scaling) to ensure the dataset is 100% ML-Ready.



## 🛠️ Tech Stack & Tools

* **Programming Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning Preprocessing:** Scikit-Learn (`StandardScaler`)
* **Environment:** Jupyter Notebook / Google Colab

## 💡 Strategic CX Insights

1. **Service Inequality:** The airline faces systemic issues affecting Economy Class and Personal Travel passengers, who constitute the vast majority of dissatisfied customers.
2. **Connectivity is a Dealbreaker:** High ratings in "Inflight Wi-Fi Service" consistently align with satisfied passengers, proving that digital cabin facilities are a primary driver of positive customer experience.
3. **Delay Data Redundancy:** A near-perfect correlation (0.97) exists between Departure Delay and Arrival Delay, indicating strong multicollinearity.

## ⚙️ ML-Ready Engineering Actions

Based on the EDA findings, the following preprocessing decisions were implemented:

* **Multicollinearity Resolution:** Dropped the `arrival_delay_in_minutes` feature entirely. This not only removed redundant information but also elegantly handled the only column containing missing values without the need for biased imputation.
* **Categorical Encoding:** Applied Target Encoding (0/1) for the `satisfaction` variable and One-Hot Encoding (`pd.get_dummies`) for nominal features (`gender`, `customer_type`, `type_of_travel`, `class`) to prevent the ML model from assuming false hierarchies.
* **Feature Scaling:** Utilized `StandardScaler` on high-variance numerical features (`age`, `flight_distance`, `departure_delay_in_minutes`). This ensures valid operational outliers (like ultra-long-haul flights) are retained without dominating the distance-based ML algorithms.

## 🚀 How to Run

1. Clone this repository:
```bash



git clone https://github.com/nadhif-royal/airline-passenger-satisfaction-eda.git

```
2. Navigate to the project directory:
```bash
cd airline-passenger-satisfaction-eda

```

3. Install the required dependencies:
```bash

pip install pandas numpy matplotlib seaborn scikit-learn

```
4. Open the Jupyter Notebook to explore the analysis and preprocessing workflow:
```bash
jupyter notebook Chapter2_Challenge_Nadhif_Rifat_Rasendriya.ipynb

```

## 👨‍💻 Author

**Nadhif Rif'at Rasendriya**

*Data Science & Product Management Enthusiast*

Connect with me on [LinkedIn](https://www.linkedin.com/in/royalnadhif50)
