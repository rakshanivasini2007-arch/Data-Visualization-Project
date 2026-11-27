# 📊 Data Visualization Using Matplotlib & Seaborn

## 📌 Project Overview

This project focuses on exploring and visualizing real-world restaurant tipping data using Python. It uses Matplotlib and Seaborn to create meaningful visualizations and identify patterns, distributions, and relationships within the dataset.

The project uses the **Seaborn Tips Dataset** to understand customer spending and tipping behavior.

## 🎯 Objectives

- Understand different types of data visualizations.
- Analyze numerical data distributions.
- Compare tip amounts across different days.
- Identify relationships between total bills and tips.
- Generate a correlation heatmap.
- Create a professional visualization dashboard.

## 🛠️ Technologies Used

- Python 3
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📂 Dataset Description

**Dataset:** Seaborn Tips Dataset

The dataset contains 244 restaurant transactions with 7 columns.

| Column | Description |
|---|---|
| total_bill | Total restaurant bill |
| tip | Tip amount |
| sex | Customer gender category |
| smoker | Smoker status |
| day | Day of the week |
| time | Lunch or dinner |
| size | Number of people in the group |

## 📈 Visualizations Created

### 1. Histogram – Total Bill Distribution
Analyzes how restaurant bills are distributed across different spending ranges.

### 2. Box Plot – Tips by Day
Compares the distribution of tip amounts across different days of the week.

### 3. Scatter Plot – Total Bill vs Tip
Identifies the relationship between restaurant bill amounts and tips, with different colors representing meal times.

### 4. Correlation Heatmap
Displays correlations between numerical variables to identify the strongest relationships.

## 🔍 Key Findings

- Most restaurant bills are concentrated between $10 and $25.
- Tip amounts vary across different days.
- Total bill and tip amount have a positive correlation of approximately 0.68.
- Group size also shows a positive relationship with total bill and tip amount.

## 📊 Project Dashboard

The project combines all four visualizations into a single dashboard for easy comparison.

**Dashboard:** `Project_02_Dashboard.png`

## 📁 Project Structure

```text
Data-Visualization-Project/
│
├── Project_02_Data_Visualization.ipynb
├── Project_02_Dashboard.png
└── README.md
```

## 🚀 How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook or Google Colab.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

4. Open `Project_02_Data_Visualization.ipynb`.
5. Run all cells to reproduce the analysis and visualizations.

## 📌 Conclusion

This project demonstrates how Python visualization libraries can transform raw data into meaningful visual insights. By using histograms, box plots, scatter plots, and correlation heatmaps, the project explores restaurant spending patterns and customer tipping behavior.

---

**Project Type:** Data Visualization

**Tools:** Python, Pandas, Matplotlib, Seaborn

**Dataset:** Seaborn Tips Dataset
