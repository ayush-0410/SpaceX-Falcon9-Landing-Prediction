# SpaceX Falcon 9 Landing Prediction Capstone 🚀

## Project Overview

This project analyzes **SpaceX Falcon 9 launch data** to explore mission trends, understand factors affecting launch and landing success, and build machine learning models to predict whether the first stage booster will successfully land.

The project was completed as part of the **IBM Data Science Professional Certificate Capstone Project**.

---

## Objectives

* Collect SpaceX launch data from API and web scraping sources
* Perform data cleaning and preprocessing
* Conduct exploratory data analysis (EDA) using visualization and SQL
* Build interactive maps using Folium
* Create dashboards using Plotly Dash
* Develop classification models to predict booster landing success
* Compare model performance and identify the best classifier

---

## Project Structure

```bash
SpaceX-Falcon9-Landing-Prediction-Capstone/
│
├── Data Collection API.ipynb
├── Data Collection Web Scraping.ipynb
├── Data Wrangling.ipynb
├── EDA Visualization.ipynb
├── EDA SQL.ipynb
├── Folium Maps.ipynb
├── Plotly Dash Dashboard.ipynb
├── Predictive Analysis.ipynb
├── my_data1.db
├── presentation.pdf
└── README.md
```

---

## Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **SQLite / SQL**
* **Folium**
* **Plotly Dash**
* **Scikit-learn**
* **Jupyter Notebook**

---

## Exploratory Data Analysis

Performed analysis on:

* Flight Number vs Launch Site
* Payload vs Launch Site
* Success Rate vs Orbit Type
* Flight Number vs Orbit Type
* Payload vs Orbit Type
* Launch Success Yearly Trend

---

## SQL Analysis

Key SQL queries included:

* Unique launch site identification
* Total payload carried by NASA missions
* Average payload by booster version
* First successful ground landing date
* Booster versions with maximum payload
* Landing outcome rankings

---

## Interactive Visual Analytics

### Folium Maps

* Launch site location markers
* Color-coded launch outcomes
* Launch site proximity analysis

### Plotly Dash Dashboard

* Launch success distribution (pie chart)
* Payload vs launch outcome scatter plot
* Interactive filtering by launch site

---

## Predictive Modeling

Built and evaluated multiple classification models:

* Logistic Regression
* Support Vector Machine (SVM)
* Decision Tree Classifier
* K-Nearest Neighbors (KNN)

### Model Evaluation

* Accuracy comparison
* Hyperparameter tuning using GridSearchCV
* Confusion Matrix visualization

---

## Key Findings

* Most Falcon 9 missions were successful.
* Payload mass and orbit type influence landing outcomes.
* Certain launch sites show higher success rates.
* Machine learning models achieved high prediction accuracy.
* The best-performing model effectively predicts landing success.

---

## Dataset

SpaceX launch dataset containing:

* Date
* Booster Version
* Launch Site
* Payload
* Payload Mass
* Orbit
* Customer
* Mission Outcome
* Landing Outcome

---

## Repository Link

GitHub Repository:
https://github.com/ayush-0410/SpaceX-Falcon9-Landing-Prediction

---

## Author

**Ayush**
IBM Data Science Capstone Project

