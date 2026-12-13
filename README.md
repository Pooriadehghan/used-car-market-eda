<div align="center">

# 🚗 Used Car Market Analysis

### Exploratory Data Analysis of the US Used Car Market

Analyzing used car listings to uncover pricing patterns, market trends, and relationships between vehicle characteristics and asking prices.

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge)

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Project Objectives](#-project-objectives)
- [Dataset](#-dataset)
- [Technologies & Libraries](#-technologies--libraries)
- [Project Workflow](#-project-workflow)
- [Research Questions](#-research-questions)
- [Statistical Analysis](#-statistical-analysis)
- [Visualizations](#-visualizations)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Expected Outcomes](#-expected-outcomes)

---

## 📖 About the Project

This project focuses on exploring the US used car market through a comprehensive **Exploratory Data Analysis (EDA)**.

Using a large collection of vehicle listings from Craigslist, the project investigates how different vehicle characteristics are associated with asking prices.

The analysis covers data cleaning, descriptive statistics, data visualization, correlation analysis, and inferential statistical testing.

The ultimate goal is to identify meaningful patterns in the used car market and present data-driven insights supported by statistical evidence.

## 🎯 Project Objectives

- Understand the distribution of used car prices.
- Investigate the relationship between vehicle characteristics and asking prices.
- Identify pricing differences across manufacturers and vehicle categories.
- Explore mileage, vehicle age, fuel type, condition, and transmission.
- Detect missing values, duplicates, and potential outliers.
- Apply statistical tests to evaluate observed differences and relationships.
- Communicate findings through interactive visualizations.

## 📂 Dataset

**Dataset:** Craigslist Cars & Trucks  
**Source:** Austin Reese – Kaggle  
**Original Size:** Approximately 426,880 records and 26 columns.

🔗 [Access the Dataset on Kaggle](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)

The dataset contains information about used vehicle listings across different US states, including:

- Price
- Manufacturer
- Model
- Year
- Condition
- Fuel Type
- Odometer
- Transmission
- Drive Type
- Vehicle Type
- Location

> **Important:** The dataset contains advertised asking prices, not verified final transaction prices. Therefore, the findings describe patterns in vehicle listings rather than actual completed sales.

The original dataset will be downloaded and processed using Python. The cleaned dataset will be generated separately after the data preparation stage.

## 🛠 Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Plotly Express | Interactive data visualization |
| Plotly Graph Objects | Advanced interactive charts |
| SciPy | Statistical analysis and hypothesis testing |
| Scikit-learn | Data preprocessing and scaling |
| Jupyter Notebook | Interactive analysis environment |

## 🔄 Project Workflow

The project follows a structured data analysis workflow:

1. **Project Setup** – Define the project structure and objectives.
2. **Data Loading** – Download and import the original dataset.
3. **Data Exploration** – Examine dataset dimensions, columns, data types, and descriptive statistics.
4. **Data Cleaning** – Identify duplicates, invalid values, and potential outliers.
5. **Missing Value Handling** – Investigate and handle missing observations.
6. **Data Standardization** – Standardize column names and categorical values.
7. **Feature Engineering** – Create useful variables such as vehicle age.
8. **Exploratory Data Analysis** – Investigate patterns and relationships.
9. **Statistical Analysis** – Perform appropriate inferential statistical tests.
10. **Data Visualization** – Build interactive charts using Plotly.
11. **Results & Conclusions** – Interpret findings and summarize insights.
12. **Final Documentation** – Organize the notebook and project outputs.

## 🔍 Research Questions

The analysis will investigate the following questions:

1. How are used car asking prices distributed?
2. Which manufacturers have the highest number of listings?
3. Which manufacturers have the highest average and median asking prices?
4. How is vehicle age associated with asking price?
5. What is the relationship between mileage and asking price?
6. Does vehicle condition relate to asking price?
7. Are there differences in asking prices across fuel types?
8. Is transmission type associated with asking price?
9. How do asking prices vary across US states?
10. Which numerical variables have the strongest correlation with asking price?

These questions may be refined after examining the actual dataset.

## 📊 Statistical Analysis

In addition to descriptive statistics, the project will use inferential statistical methods to evaluate selected research questions.

Potential statistical methods include:

- **Independent Samples T-Test:** Comparing average prices between two independent groups.
- **One-Way ANOVA:** Comparing average prices across multiple groups.
- **Pearson Correlation:** Measuring linear relationships between numerical variables.
- **Spearman Correlation:** Evaluating monotonic relationships between variables.
- **Chi-Square Test:** Investigating associations between categorical variables.

The final selection of statistical tests will depend on the data characteristics and the assumptions of each method.

Where appropriate, effect sizes and practical significance will be considered alongside p-values.

## 📈 Visualizations

Interactive visualizations will be developed primarily with Plotly.

Planned chart types include:

- Histograms
- Box Plots
- Scatter Plots
- Bar Charts
- Pie Charts
- Violin Plots
- Correlation Heatmaps

All visualizations will be selected according to the analytical questions they are intended to answer.

## 📁 Project Structure

```text
used-car-market-eda/
│
├── data/
│   └── cleaned_data.csv
│
├── notebooks/
│   └── used_car_market_analysis.ipynb
│
├── plots/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Pooriadehghan/used-car-market-eda.git
```

Navigate to the project directory:

```bash
cd used-car-market-eda
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

## 🏁 Expected Outcomes

By the end of this project, we aim to:

- Develop a cleaned and structured dataset.
- Understand the main characteristics of the US used car listing market.
- Identify important relationships between vehicle features and asking prices.
- Evaluate selected hypotheses using statistical tests.
- Create interactive and informative visualizations.
- Present clear, evidence-based conclusions.

---

<div align="center">

### 📌 Project Status: In Progress

**Built with Python, Pandas, Plotly & Statistical Analysis**

*Turning raw vehicle listings into meaningful insights.*

</div>
