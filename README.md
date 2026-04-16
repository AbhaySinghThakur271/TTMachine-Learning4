# 🌍 Global Pollution Analysis and Energy Recovery using  Naive Bayes, K-Nearest Neighbors (KNN), Decision Tree

## 📌 Project Overview

This project analyzes global pollution data and classifies countries into **Low, Medium, and High pollution levels** using machine learning models. It also studies how pollution impacts **energy recovery efficiency** and provides actionable recommendations for sustainability.

---

## 🎯 Objective

* Classify countries based on pollution severity
* Compare performance of multiple ML models
* Analyze relationship between pollution and energy recovery
* Provide data-driven environmental insights

---

## 📂 Dataset Features

The dataset contains the following columns:

* Country
* Year
* Air_Pollution_Index
* Water_Pollution_Index
* Soil_Pollution_Index
* Industrial_Waste (in tons)
* Energy_Recovered (in GWh)
* CO2_Emissions (in MT)
* Renewable_Energy (%)
* Plastic_Waste_Produced (in tons)
* Energy_Consumption_Per_Capita (in MWh)
* Population (in millions)
* GDP_Per_Capita (in USD)

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas & NumPy
* Scikit-learn
* Matplotlib & Seaborn
* Jupyter Notebook

---

## 🔄 Workflow

### 1. Data Preprocessing

* Handled missing values using median imputation
* Encoded categorical features (Country, Pollution Level)
* Applied feature scaling (StandardScaler)

### 2. Feature Engineering

* Created **Pollution Score**
* Classified into:

  * Low
  * Medium
  * High

### 3. Model Implementation

* Naive Bayes
* K-Nearest Neighbors (KNN)
* Decision Tree

### 4. Model Evaluation

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## 📊 Results

| Model         | Performance |
| ------------- | ----------- |
| Naive Bayes   | Moderate    |
| KNN           | Good        |
| Decision Tree | Best        |

* Decision Tree performed best due to handling **non-linear relationships**
* Pollution is strongly influenced by:

  * CO2 Emissions
  * Industrial Waste
  * Renewable Energy (%)

---

## 🔍 Key Insights

* High pollution → Low energy recovery efficiency
* Low pollution → Higher renewable energy usage
* Waste management directly impacts sustainability

---

## 🌱 Recommendations

* Improve waste-to-energy systems
* Reduce CO2 emissions
* Increase renewable energy adoption
* Enforce strict industrial regulations
* Promote sustainable consumption

---

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/global-pollution-analysis.git
```

2. Navigate to the project folder:

```bash
cd global-pollution-analysis
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📁 Project Structure

```
├── Global_Pollution_Analysis.csv
├── pollution_analysis.ipynb
├── README.md
├── requirements.txt
```

---

## 🚀 Future Improvements

* Add deep learning models
* Real-time pollution prediction
* Interactive dashboard (Power BI / Streamlit)

---

