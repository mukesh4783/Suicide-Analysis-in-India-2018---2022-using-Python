# 📊 Suicide Analysis in India (2018–2022)

A data-driven interactive dashboard analyzing suicide trends across India using Python and Jupyter Notebook.

---

## 🚀 Project Overview

This project explores suicide data in India from **2018 to 2022**, sourced from the **National Crime Records Bureau (NCRB)**.  

The goal is to uncover meaningful insights across:
- 📍 Geographic distribution (State-wise analysis)
- 👥 Gender disparities
- 📊 Socioeconomic factors (education, income, profession, marital status)
- 📈 Yearly trends and growth patterns  

The analysis is implemented as an **interactive dashboard** built using Python.

---

## 🧠 Key Insights

- 📈 Suicide cases increased by **~27.3%** over 5 years  
- 👨‍🦱 Males account for **~70–73%** of total cases  
- 🗺️ Top 5 states contribute **~65% of total suicides**  
- 🏠 **Family problems** are the leading cause  
- 💰 **Low-income groups (< ₹1 lakh/year)** are most vulnerable  
- 👷 Daily wage earners and housewives show high risk  
- 🎓 Lower education levels correlate with higher cases  

---

## 🗂️ Dataset Information

- **Source:** NCRB (Accidental Deaths & Suicides in India)  
- **Time Period:** 2018–2022  
- **Coverage:** 36 States & UTs  
- **Categories:**
  - Cause
  - Economic Status
  - Educational Status
  - Marital Status
  - Profession  

- **Total Records:** ~18,000+ rows  
- **Total Cases:** ~4.28 million  

---

## ⚙️ Tech Stack

- **Python**
- **Pandas** – Data cleaning & transformation  
- **Panel** – Dashboard framework  
- **HoloViz (hvPlot)** – Interactive visualizations  
- **Matplotlib** – Static plots  
- **Jupyter Notebook** – Development environment  

---

## 🧹 Data Preprocessing

The project involved:

- Dropping irrelevant columns (`id`, `state_code`)  
- Standardizing column names across datasets  
- Creating unified schema:
  - `Year`, `State`, `Gender`, `Category`, `Subcategory`, `Value`  
- Handling missing values  
- Concatenating multiple datasets into one master dataframe  

---

## 📊 Dashboard Features

The dashboard is divided into **3 interactive tabs**:

### 🟦 1. Overview
- KPI metrics  
- Gender distribution  
- Yearly trend analysis  
- Heatmap (Year vs Gender)  

---

### 🟩 2. State Analysis
- Top 10 states (bar chart)  
- State-wise trend comparison  
- Year vs State heatmap  

---

### 🟨 3. Categorical Analysis
- Category breakdown  
- Category vs Year heatmap  
- Top subcategories (causes, professions, etc.)  

---

## 🎛️ Interactivity

- 📅 Year selection  
- 👥 Gender filter  
- 📂 Category filter  

All visualizations update dynamically based on user input.

---

## 📁 Project Structure

```
project/
│── project.ipynb
│── datasets/
│   ├── suicides-by-causes.csv
│   ├── suicides-by-economic-status.csv
│   ├── suicides-by-educational-status.csv
│   ├── suicides-by-marital-status.csv
│   ├── suicides-by-profession-wise.csv
```

---

## ▶️ How to Run

1. Clone the repository  
```bash
git clone https://github.com/mukesh4783/Suicide-Analysis-in-India-2018---2022-using-Python.git
```

2. Install dependencies  
```bash
pip install pandas panel hvplot matplotlib
```

3. Run Jupyter Notebook  
```bash
jupyter notebook
```

4. Open `project.ipynb` and run all cells  

---

## 🎯 Future Improvements

- 📊 Per-capita analysis (population normalized)  
- 🤖 Machine learning predictions  
- 🌐 Deploy as web app (Streamlit / Dash)  
- 📍 District-level analysis  

---

## 🙏 Acknowledgement

Data sourced from NCRB, Government of India.

---

## 📌 Conclusion

This project demonstrates how **data visualization and analytics** can help understand complex social issues and support data-driven decision-making.

---

# ⭐ If you found this useful, consider starring the repo!


## Add screenshots HERE
