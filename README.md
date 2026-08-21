## 📊 Exploratory Data Analysis (EDA) – Food Delivery Time Prediction

This notebook performs a comprehensive **Exploratory Data Analysis** on a real-world food delivery dataset to understand the key factors influencing delivery time (`Time_taken(min)`).

---

### 🎯 Objective

- Clean and prepare the dataset for modeling  
- Analyze the distribution and relationships of features  
- Identify the most important drivers of delivery time  
- Extract actionable business insights for food delivery platforms  

---

### 📁 Dataset Overview

| Attribute              | Details                          |
|------------------------|----------------------------------|
| **Rows**               | 45,593                           |
| **Columns**            | 20                               |
| **Target Variable**    | `Time_taken(min)` (Regression)   |
| **Problem Type**       | Supervised Regression            |

**Key Feature Categories:**
- Delivery Personnel (Age, Ratings)
- Geographical (Restaurant & Delivery coordinates)
- Temporal (Order Date, Order Time, Pickup Time)
- Environmental (Weather, Traffic Density, Festival)
- Vehicle & Order characteristics
- City type

---

### 🧹 Data Cleaning & Feature Engineering

- Converted string `"NaN"` values to actual nulls  
- Fixed data types (Age, Ratings, Multiple Deliveries → numeric)  
- Cleaned target variable (`Time_taken(min)`)  
- Standardized weather labels  
- Converted date/time columns to proper datetime format  
- Created **Preparation_Time** feature (Pickup – Order time)  
- Handled midnight crossover for negative preparation times  
- Identified invalid GPS coordinates (0,0)

---

### 🔍 Key Insights from EDA

| Area                     | Finding                                                                 |
|--------------------------|-------------------------------------------------------------------------|
| **Delivery Time**        | Average ≈ **26 minutes** (most deliveries between 18–35 min)           |
| **Preparation Time**     | Average ≈ **10 minutes** (highly consistent)                           |
| **Delivery Partners**    | Average age ≈ **30 years**, mean rating **4.63 / 5**                   |
| **Multiple Deliveries**  | Majority of riders handle **only 1 order** at a time                   |
| **Peak Hours**           | Highest order volume between **6 PM – 11 PM**                          |
| **Geography**            | Clear spatial clusters; few invalid (0,0) coordinates detected         |
| **Vehicle Condition**    | Ratings 0, 1, 2 are almost equally distributed                         |

---

### 📈 Recommended Visualizations Included

- Histogram of delivery time  
- Boxplots: Delivery time vs Traffic / Weather  
- Scatter plot: Distance vs Delivery time  
- Hour-wise Order & Pickup distribution  
- Correlation heatmap  
- Count plots for categorical features  

---

### 🧠 Business Takeaways

- Evening hours (6–11 PM) are the busiest period  
- Traffic density and weather are major delay drivers  
- Restaurant preparation time is highly standardized  
- Delivery partners maintain excellent customer ratings  
- Operations are efficient with minimal delay between order and pickup  

---

### 🛠️ Tech Stack

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- SciPy  
