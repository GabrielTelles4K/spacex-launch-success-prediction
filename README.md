# 🚀 SpaceX Launch Success Prediction

## 📘 Project Overview
This project performs a **comprehensive data-driven analysis of SpaceX Falcon 9 launches**, combining real API data, web scraping, SQL querying, visualization, and machine learning modeling to **predict the success of rocket landings**.

The analysis demonstrates how **data science methodologies** can be applied to real-world aerospace operations — from data acquisition and cleaning to exploratory analysis and predictive modeling.

---

## 🧩 Objectives
- Retrieve and process SpaceX launch data from the **SpaceX REST API** and **web scraping** sources.
- Perform **data wrangling** to clean, transform, and prepare the dataset for analysis.
- Conduct **exploratory data analysis (EDA)** using Python, SQL, and visualization libraries.
- Build **interactive visualizations** with **Folium** (maps) and **Plotly Dash** (dashboard).
- Train and compare **machine learning models** to predict **landing success**.
- Identify **patterns and features** most correlated with successful launches.

---

## 🧠 Methodology
The workflow followed a **complete data science pipeline**:

1. **Data Collection**
   - Retrieved launch data from the **SpaceX REST API**.
   - Complemented information (payload mass, orbit, mission outcome) using **web scraping** from the official SpaceX site.

2. **Data Wrangling**
   - Cleaned missing and inconsistent values.
   - Normalized categorical variables.
   - Created the binary feature `Class` (1 = success, 0 = failure).

3. **Exploratory Data Analysis**
   - Used **Matplotlib** and **Seaborn** for visual insights.
   - Conducted **SQL queries** to explore aggregated launch statistics.
   - Developed **interactive Folium maps** for spatial analysis.

4. **Visualization**
   - Built **interactive dashboards** in Plotly Dash for dynamic exploration.
   - Visualized success rates by site, orbit type, and payload mass.

5. **Predictive Modeling**
   - Applied and compared four supervised learning algorithms:
     - Logistic Regression  
     - Decision Tree Classifier  
     - K-Nearest Neighbors (KNN)  
     - Support Vector Machine (SVM)
   - Evaluated models using **accuracy score** and **confusion matrix**.
   - **Best model:** Decision Tree Classifier with **87.5% accuracy**.

---

## 📊 Key Results
- Launch success rate has **steadily increased** since 2010.
- **CCAFS LC-40** and **KSC LC-39A** showed the **highest success frequencies**.
- Launch success is influenced by **payload mass, orbit type, and launch site**.
- **Decision Tree model** outperformed others in predictive accuracy.

---

## 🗺️ Visual Highlights
- **Folium Maps:** Show spatial distribution of launch sites and success density.
- **Plotly Dash Dashboard:** Interactive analysis of success by site and payload.
- **SQL Analysis:** Aggregate and filter data to reveal operational patterns.

---

## ⚙️ Technologies Used
| Category | Tools & Libraries |
|-----------|------------------|
| **Data Retrieval** | SpaceX REST API, BeautifulSoup |
| **Data Processing** | Pandas, NumPy |
| **Database** | SQLite, SQLAlchemy |
| **Visualization** | Matplotlib, Seaborn, Folium, Plotly Dash |
| **Machine Learning** | Scikit-learn |
| **Environment** | Jupyter Notebook, Python 3.8 |




