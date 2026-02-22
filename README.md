# Fatal Police Shootings Data Analysis

This repository contains a comprehensive data analysis project on fatal police shootings in the United States, based on publicly available data (including the Washington Post dataset).

The project focuses on:

- Data preprocessing and cleaning  
- Exploratory Data Analysis (EDA)  
- Demographic and geographic trend analysis  
- Temporal pattern identification  
- Visualization and reporting  

The analysis aims to uncover meaningful insights from structured data using statistical summaries and visual exploration.

---

## Project Objectives

- Clean and preprocess raw incident-level data  
- Identify demographic patterns (age, gender, race)  
- Analyze geographic distribution across states  
- Examine body camera usage trends  
- Study armed vs unarmed status distribution  
- Explore temporal trends (monthly and yearly patterns)  
- Build a reproducible data analysis workflow  

---

## Dataset

The primary dataset includes fatal police shooting incidents with fields such as:

- Date  
- Age  
- Gender  
- Race  
- State  
- Armed status  
- Body camera usage  
- Geographic coordinates  

Two versions are maintained:

- `fatal-police-shootings-data.csv` (raw dataset)  
- `fatal-police-shootings-cleaned.csv` (post-preprocessing dataset)  

---

## Repository Structure

```
fatal-police-shootings-analysis/
│
├── fatal-police-shootings-data.csv
├── fatal-police-shootings-cleaned.csv
├── analyse.py
├── prepros.py
├── v3.py
├── v4.py
├── age_distribution.png
├── armed_status.png
├── body_camera_pie.png
├── gender_race_distribution.png
├── monthly_incidents.png
├── top_states.png
├── yearwise_bodycam.png
├── map.html
├── report before preprocessing.docx
├── report after pre processing.docx
└── README.md
```

---

## Data Preprocessing

The preprocessing pipeline includes:

- Handling missing values  
- Standardizing categorical variables  
- Cleaning inconsistent entries  
- Date parsing and feature extraction (year, month)  
- Removing irrelevant columns  
- Creating derived features for analysis  

Scripts:

- `prepros.py` – Data cleaning and preprocessing  
- `analyse.py` – Core exploratory data analysis  
- `v3.py` and `v4.py` – Extended analysis versions and refinements  

Documentation:

- Report before preprocessing  
- Report after preprocessing  

This ensures transparency in data transformation steps.

---

## Exploratory Data Analysis (EDA)

### 1. Demographic Analysis

- Age distribution of victims (`age_distribution.png`)  
- Gender and race distribution (`gender_race_distribution.png`)  

Key Insight:
Demographic disparities are visible across age and racial groups.

---

### 2. Armed vs Unarmed Status

- Armed status distribution (`armed_status.png`)  

Key Insight:
Armed status significantly influences reported incident frequency.

---

### 3. Body Camera Usage

- Body camera usage pie chart (`body_camera_pie.png`)  
- Year-wise body camera adoption (`yearwise_bodycam.png`)  

Key Insight:
Body camera usage has increased over time, though adoption varies across states.

---

### 4. Geographic Distribution

- Top states by incident count (`top_states.png`)  
- Interactive incident map (`map.html`) using Folium  

Key Insight:
Certain states account for disproportionately higher fatal shooting counts.

---

### 5. Temporal Trends

- Monthly incident trends (`monthly_incidents.png`)  
- Year-wise fluctuations  

Key Insight:
Seasonal patterns and long-term fluctuations are visible in incident frequency.

---

## Key Insights Summary

- Clear demographic patterns exist across age, race, and gender.  
- Geographic concentration is uneven across states.  
- Body camera adoption has increased over the years.  
- Armed vs unarmed status plays a significant role in incident reporting patterns.  
- Temporal analysis reveals both seasonal variation and long-term changes.  

---

## Tools and Technologies

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Folium (for interactive maps)  
- Jupyter Notebook / Python Scripts  
- MS Word (for documentation reports)  
- GitHub for version control  

---

## Analytical Approach

1. Raw data inspection  
2. Data cleaning and preprocessing  
3. Feature extraction  
4. Aggregation and grouping  
5. Visualization-based analysis  
6. Documentation of findings  

The project emphasizes reproducibility and structured workflow.

---

## Future Enhancements

- Statistical hypothesis testing  
- Predictive modeling using machine learning  
- State-wise clustering analysis  
- Interactive dashboard deployment (Streamlit or Plotly Dash)  
- Integration of socio-economic or policy-related variables  
- Automated reporting pipeline  

---

## Ethical Considerations

This project is conducted for analytical and educational purposes only.  
The findings should be interpreted responsibly and within social context.  
Data analysis does not imply causation and should not replace comprehensive policy research.

---

## Author

Nishant Rajora    
Focused on applied data analysis, visualization, and societal data insights
