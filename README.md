# 🚗 Used Car Market Analysis
### Exploratory Data Analysis of the US Used Car Market

An exploratory data analysis project focused on Craigslist used vehicle listings in the United States. The project examines asking price distributions, manufacturer trends, vehicle characteristics, geographical differences, and relationships between numerical variables using Python and interactive visualizations.

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Project Objectives](#-project-objectives)
- [Dataset](#-dataset)
- [Technologies and Libraries](#-technologies-and-libraries)
- [Project Workflow](#-project-workflow)
- [Research Questions](#-research-questions)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Statistical Analysis](#-statistical-analysis)
- [Key Findings](#-key-findings)
- [Limitations](#-limitations)
- [Project Structure](#-project-structure)
- [Installation and Usage](#-installation-and-usage)

---

## 📖 About the Project

This project explores the US used car market using vehicle listings collected from Craigslist.

The analysis follows a structured data analysis workflow, including data exploration, cleaning, missing value handling, feature engineering, exploratory data analysis, statistical testing, and interpretation of results.

The main objective is to understand how vehicle characteristics and listing locations are associated with advertised asking prices.

All findings are based on the available listing data and should not be interpreted as actual vehicle transaction prices.

---

## 🎯 Project Objectives

- Examine the distribution of used vehicle asking prices.
- Identify the most frequently listed vehicle manufacturers.
- Investigate relationships between vehicle age, mileage, and asking prices.
- Compare asking prices across vehicle conditions, fuel types, and transmission types.
- Explore geographical differences in vehicle asking prices.
- Examine correlations between numerical variables.
- Apply appropriate statistical methods while considering their assumptions.
- Present findings through interactive Plotly visualizations.

---

## 📂 Dataset

**Dataset:** Craigslist Cars & Trucks  
**Source:** Austin Reese — Kaggle  
**Version:** 11

[Access the dataset on Kaggle](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)

The original dataset used in this project contains:

- **295,451 rows**
- **41 columns**

The dataset includes information about vehicle listings across the United States, such as:

- Price
- Manufacturer
- Model
- Year
- Condition
- Fuel type
- Odometer
- Transmission
- Drive type
- Vehicle type
- Location

The dataset is not included in this GitHub repository because of its size. It is downloaded separately and loaded locally during the analysis.

> **Important:** The dataset contains advertised asking prices rather than verified transaction prices. Therefore, the findings describe listing market patterns, not actual completed sales.

---

## 🛠 Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Plotly Express | Interactive data visualization |
| Plotly Graph Objects | Advanced interactive charts |
| SciPy | Statistical analysis and hypothesis testing |
| Scikit-learn | Data preprocessing and scaling |
| KaggleHub | Dataset retrieval |
| Jupyter Notebook | Interactive analysis environment |

---

## 🔄 Project Workflow

The project is organized into the following stages:

1. Introduction and project setup
2. Importing libraries
3. Loading the dataset
4. Initial data exploration
5. Data cleaning
6. Handling missing values
7. Data standardization
8. Feature engineering
9. Defining research questions
10. Exploratory data analysis
11. Inferential statistical analysis
12. Findings and conclusions
13. Final summary

---

## 🔍 Research Questions

The analysis addresses nine main research questions:

1. How are used vehicle asking prices distributed?
2. Which manufacturers have the highest number of listings, and how do their asking prices compare?
3. How is vehicle age associated with asking price?
4. What is the relationship between mileage and asking price?
5. How does vehicle condition relate to asking price?
6. How do asking prices vary across fuel types?
7. How do asking prices vary across transmission types?
8. How do asking prices differ across US states and geographical regions?
9. What relationships and correlations exist between the numerical variables?

---

## 📊 Exploratory Data Analysis

The exploratory analysis investigates the following areas:

- **Price Distribution:** Examining price distributions, summary statistics, and extreme values.
- **Manufacturer Analysis:** Comparing listing frequencies and asking prices across manufacturers.
- **Vehicle Age:** Exploring how vehicle age relates to asking prices.
- **Mileage Analysis:** Investigating the relationship between odometer readings, mileage per year, and asking prices.
- **Condition Analysis:** Comparing asking prices across vehicle condition categories.
- **Fuel Analysis:** Examining price differences across fuel types.
- **Transmission Analysis:** Comparing asking prices across transmission categories.
- **Geographical Analysis:** Investigating price variations across states and regions.
- **Correlation Analysis:** Examining linear relationships between numerical variables.

Interactive visualizations are primarily created using Plotly.

---

## 📐 Statistical Analysis

The inferential statistical analysis focuses on examining the homogeneity of variances across independent vehicle groups.

The **Levene's test** is used to evaluate whether price variances are equal across categories of:

- Vehicle condition
- Fuel type
- Transmission type

The tests are conducted using both original and logarithmically transformed prices.

The results indicate that the equal-variance assumption is violated across all three comparisons, even after logarithmic transformation.

Consequently, conventional one-way ANOVA was not applied. The final interpretation distinguishes descriptive group differences from statistically supported inferential conclusions.

Pearson correlation is also used in the exploratory analysis to measure linear relationships between numerical variables.

---

## 💡 Key Findings

The analysis highlights several patterns in the used car listings:

- Vehicle asking prices are strongly right-skewed.
- Ford is the most frequently listed manufacturer in the dataset.
- Asking prices generally tend to be lower for older vehicles.
- Odometer readings show a negative relationship with asking prices.
- Asking prices vary considerably across vehicle condition, fuel, and transmission categories.
- Geographical differences are observable across states and metropolitan regions.
- The relationship between mileage per year and asking price is considerably weaker than the relationship between total odometer readings and asking price.

These findings describe associations and observed patterns rather than causal relationships.

---

## ⚠️ Limitations

Several limitations should be considered when interpreting the results:

- Asking prices may differ from actual transaction prices.
- The dataset contains missing values and potentially inaccurate listings.
- Some vehicle categories have substantially different sample sizes.
- Price distributions are highly skewed.
- Levene's test indicates unequal variances across the examined groups.
- Pearson correlation measures linear relationships and does not establish causation.
- The dataset represents a particular collection of Craigslist listings and may not fully represent the entire US used car market.

---

## 📁 Project Structure

```text
used-car-market-eda/
│
├── notebooks/
│   └── used_car_market_analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

The dataset is stored locally in the `data/` directory and is excluded from version control.

---

## ⚙️ Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/Pooriadehghan/used-car-market-eda.git
```

### 2. Navigate to the project directory

```bash
cd used-car-market-eda
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the analysis notebook

Navigate to:

```text
notebooks/used_car_market_analysis.ipynb
```

Follow the notebook cells sequentially to reproduce the analysis.

The dataset can be downloaded using KaggleHub or loaded from the local `data/vehicles.csv` file.

---

## 📌 Project Status

**Final review in progress**

Built with Python, Pandas, NumPy, Plotly, SciPy, and Scikit-learn.

Turning raw vehicle listings into meaningful market insights.
