# EDA_hotel-booking_FM1130
# 🏨 Exploratory Data Analysis (EDA) on Hotel Booking Dataset

**Student Roll No:** FM1130  
**Project File:** EDA_hotel_booking_FM1130.ipynb  
**Dataset:** hotel_bookings.csv  
**Platform:** Google Colab  
**Submission Type:** EDA Project  

---

## 📂 Project Overview

This project performs an in-depth **Exploratory Data Analysis (EDA)** on the **Hotel Booking Demand Dataset**, which contains booking information for a city hotel and a resort hotel.  

The analysis identifies trends, data quality issues, and patterns related to guest bookings, cancellations, and pricing.  

---

## 🎯 Objectives

1. Perform data overview and quality checks  
2. Clean and preprocess the dataset  
3. Analyze key booking patterns  
4. Visualize important relationships  
5. Derive actionable business insights  

---

## 🧰 Tools and Libraries Used

- **Python**
- **Pandas** – Data manipulation  
- **NumPy** – Numerical operations  
- **Matplotlib & Seaborn** – Data visualization  
- **Scikit-learn** – Encoding, scaling, and PCA  
- **Google Colab** – Code execution environment  

---

## 🗂️ Project Structure

EDA_hotel_booking_FM1130/
│
├── EDA_hotel_booking_FM1130.ipynb
├── README.md
└── hotel_bookings.csv


---

## 🔍 EDA Steps Performed

### 1. Dataset Overview
- Displayed first and last few rows  
- Checked dataset shape, column names, and data types  
- Calculated missing values and unique values per column  

### 2. Data Quality Checks
- Identified missing data, duplicates, and invalid entries (negative values)  
- Fixed inconsistent text formatting (extra spaces, casing issues)  

### 3. Data Cleaning
- Handled missing data (imputed or dropped)  
- Removed duplicates and invalid records  
- Standardized column formats  

### 4. Descriptive Statistics
- Computed mean, median, mode, variance, skewness, and kurtosis  
- Generated frequency counts for categorical variables  

### 5. Data Transformation & Encoding
- Applied Label Encoding for categorical features  
- Standardized numerical columns using `StandardScaler`  

### 6. Outlier Detection
- Used **IQR** method and boxplots to identify and treat outliers  

### 7. Data Visualization
- **Univariate:** Histograms, boxplots, and bar charts  
- **Bivariate:** Scatter plots and correlation heatmaps  
- **Multivariate (optional):** PCA visualization and pair plots  

### 8. Insights & Interpretation
- City hotels have higher booking frequency than resort hotels  
- Resort hotels show higher average daily rates (ADR)  
- Longer lead times are linked with higher cancellation rates  
- Most customers prefer non-deposit bookings  
- Peak ADR values occur during holidays or high-demand periods  

---

## 📊 Key Findings

| Insight | Observation |
|----------|--------------|
| Booking Type | City hotels get more bookings |
| Price Trend | Resort hotels have higher ADR |
| Cancellations | Increase with longer lead time |
| Deposits | Most bookings are non-deposit |
| Outliers | Found in ADR due to high-demand periods |

---

## 💡 Business Implications

- **Dynamic Pricing:** Adjust ADR based on demand and booking lead time  
- **Cancellation Management:** Modify deposit policies for long lead-time bookings  
- **Marketing:** Promote resort hotels during low seasons to balance occupancy  
- **Forecasting:** Use data trends for seasonal demand prediction  

---

## 🔗 Dataset Source

- **Original Source:** [Kaggle – Hotel Booking Demand Dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)  
- **Working Copy:** Uploaded to Google Drive ([public link used in notebook](https://drive.google.com/file/d/1mELejEs3HZqL-IWPOhZml2PGO9WL1glB/view?usp=drive_link))

---

## 📁 Repository Link Format

Your GitHub repository should be named as:


---

## 👩‍💻 Author

**Name:** Sunil kondiba kalyankar  
**Roll No:** FM1130  
**Course:** FY MSC CS
**Institution:** MIT ACSC 

---

⭐ *End of README* 
