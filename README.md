## 📊 Forecasting in Excel

<!-- Table of Contents with HTML anchors -->
## 📑 Table of Contents
- <a href="#project-overview">Project Overview</a>  
- <a href="#dataset">Dataset</a>  
- <a href="#methods-used">Methods Used</a>   
- <a href="#results">Results</a> 
- <a href="#tools--technologies">Tools & Technologies</a>  
- <a href="#key-insights">Key Insights</a>  
- <a href="#conclusion">Conclusion</a>  
- <a href="#project-structure"> Project Folder Structure</a>  
- <a href="Author--Contact">Author & Contact</a>

---

<a id="project-overview"></a>

## 📌 Project Overview

This project demonstrates **time-series forecasting** using **Excel (LibreOffice Calc)**. The dataset contains the number of views on a video across different dates. Using this data, we applied forecasting techniques to **predict future views.**

The project includes:

- Forecasting using **Excel functions** (`FORECAST`, `FORECAST.LINEAR`)

- Forecasting using **graph trendlines with Polynomial Regression**

- Comparison of actual vs predicted values

---

<a id="dataset"></a>

## 📂 Dataset

The dataset consists of daily video views for different dates. Example:

**Date**	**Views**
01/06/22	58
02/06/22	63
03/06/22	67
...	...
25/06/22	308

---

<a id="methods-used"></a>

## 🔧 Methods Used
1. **Forecasting using Excel Functions**

- Used the `FORECAST()` and `FORECAST.LINEAR()` functions to predict future values based on historical data.

- Formula applied:
```
FORECAST.LINEAR(new_date, known_values, known_dates)
```

- Example predictions:

Date	Actual Views	Forecasted (Function)	Forecasted (Formula)
15/01/23	1671	1750	1750
16/01/23	1783	1754	1754
17/01/23	1847	1758	1758
21/01/23	2485	1771	1771

---

 2. **Forecasting using Graph Trendline**

- Created a **scatter plot** of views vs. dates.

- Appplied a **Polynomial Regression (degree 3)** trendline to fit the data.

- Displayed the regression equation and **R² value** for accuracy measurement.

 **Trendline Equation (example):**
```
f(x) = 0.0006851x³ – 0.2341x² + 27.54x – 79.09
R² = 0.7827
```

- The polynomial curve was used to extrapolate (predict) values for the next **90 days**.

- Higher degree polynomial regression captures fluctuations and growth trends in video views.

---

<a id="results"></a>

## 📈 Results

- **Function-based forecasting** gives stable, linear predictions.

- **Polynomial regression** forecasting provides a more realistic curve fitting with seasonal spikes.

- Accuracy (R²) for polynomial regression was **~0.78**, showing a good fit between actual and predicted data.

---

<a id="tools--technologies"></a>

## 🚀 Tools & Technologies

- **LibreOffice Calc (Excel alternative)**

- **Functions used:** `FORECAST()`, `FORECAST.LINEAR()`

- **Regression Analysis:** Polynomial (degree 3) trendline

---

<a id="key-insights"></a>

## 📌 Key Insights

- Forecasting helps in predicting future video performance.

- Polynomial regression is more suitable for data with **non-linear growth trends.**

- Excel provides both **formula-based** and **visual graph-based** forecasting options.

---

<a id="conclusion"></a>

## 📜 Conclusion

This project showcases how **Excel forecasting** techniques can be applied to **time-series video view data**. Both **function-based linear forecasting** and **polynomial regression trendline forecasting** were used. The polynomial regression model (degree 3) provided better fitting to actual data, making it useful for predicting future video trends.

---

<a id="project-structure"></a>

## 📂  Project Structure
```
Time-Series-Forecasting-in-Excel/
│── data/
│   └── video_views.csv      # Raw dataset (Date, Views)
│
│── excel/
│   └── Forecasting_in_EXCEL.ods   # Original Excel/Calc file
│
│── screenshots/
│   ├── forecast_function.png      # Screenshot of FORECAST() function results
│   ├── polynomial_trendline.png   # Polynomial regression chart
│
│── README.md               # Documentation (project explanation)
│── .gitignore              # To ignore unnecessary files
```

---

<a id="Author--Contact"></a>

## Author & Contact
**Chirag Tomar**

Data Analyst

📧 Email: tomarchirag431@gmail.com

🔗 [LinkedIn](https://www.linkedin.com/in/chirag-tomar-28a522376/)

🔗 [LeetCode](https://leetcode.com/u/codewithchirag18/)