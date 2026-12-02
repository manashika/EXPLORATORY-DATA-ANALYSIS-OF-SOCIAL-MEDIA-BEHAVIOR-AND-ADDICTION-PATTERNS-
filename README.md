# Exploratory Data Analysis of Social Media Behavior and Addiction Patterns

## 📌 Project Overview

Social media has become an important part of everyday life. However, excessive usage can affect productivity, time management, and personal well-being.

This project focuses on analyzing social media usage patterns and understanding the factors associated with social media addiction.

Using Exploratory Data Analysis (EDA), I explored user demographics, platform preferences, viewing habits, satisfaction levels, and addiction patterns to identify meaningful trends and relationships in the dataset.

## 🎯 Project Objectives

- Analyze social media usage patterns across different age groups and professions.
- Understand user preferences for different social media platforms.
- Explore the relationship between time spent and addiction levels.
- Examine how video categories and watch reasons relate to addiction.
- Compare social media behavior across different professions.
- Identify meaningful patterns through statistical analysis and visualization.

## 📊 Dataset Information

The project uses the **Time Wasters on Social Media** dataset.

| Description | Details |
|---|---|
| Total Records | 1,000 |
| Total Features | 14 |
| Numerical Features | 7 |
| Categorical Features | 7 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Target Variable | Addiction Level |

### Dataset Attributes

- UserID
- Age
- Gender
- Location
- Profession
- Platform
- Total Time Spent
- Video Category
- Time Spent On Video
- Number of Videos Watched
- Frequency
- Satisfaction
- Watch Reason
- Addiction Level

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |

## 🔍 Project Workflow

**1. Data Loading**
- Imported the dataset using Pandas.
- Examined the dataset using `head()`, `tail()`, and `shape`.

**2. Data Inspection**
- Checked column names and data types.
- Used `info()` and `describe()` to understand the dataset.
- Examined numerical and categorical variables.

**3. Data Cleaning**
- Checked for missing values.
- Checked duplicate records.
- Corrected location spelling inconsistencies (Barzil to Brazil).
- Standardized profession naming (driver to Driver).

**4. Exploratory Data Analysis**
- Performed descriptive statistical analysis.
- Used `value_counts()` to examine categorical distributions.
- Applied `groupby()` and aggregation operations to compare user behavior.

**5. Data Visualization**
- Created pie charts, bar plots, scatter plots, and heatmaps.
- Compared addiction levels across different platforms, professions, and usage patterns.

## 📈 Analysis & Visualizations

The following analyses were performed:

1. **Gender Distribution:** Analyzed the distribution of male and female social media users using a pie chart.

2. **Location vs Addiction Level:** Compared addiction levels across different geographical locations.

3. **Video Category vs Platform:** Examined addiction levels across different video categories on Instagram, Facebook, YouTube, and TikTok.

4. **Frequency of Usage:** Compared average time spent and addiction levels based on usage frequency.

5. **Watch Reason vs Addiction:** Explored how different reasons for watching content relate to addiction levels.

6. **Profession vs Addiction:** Compared addiction levels across different professions.

7. **Manager vs Driver Comparison:** Analyzed differences in addiction levels between managers and drivers based on their reasons for watching videos.

8. **Satisfaction vs Addiction:** Used a scatter plot to explore the relationship between user satisfaction and addiction levels.

9. **Manager Content Preferences:** Analyzed video category preferences of managers across different social media platforms using pie charts.

10. **Driver Content Preferences:** Examined video category preferences of drivers across different platforms.

11. **Frequency vs Watch Reason:** Explored addiction levels based on usage frequency and reasons for watching content.

12. **Profession vs Platform:** Created a heatmap to compare average addiction levels across professions and social media platforms.

## 💡 Key Findings

- Users aged 18–30 represented the largest age group in the dataset.
- TikTok recorded the highest total time spent among the platforms examined.
- Instagram and Facebook showed comparatively higher addiction levels in the platform comparison.
- Evening and nighttime usage showed higher addiction levels in the documented analysis.
- Students, managers, and drivers showed higher addiction scores among the professions examined.
- Cashiers recorded the highest average screen time in the documented analysis.
- Boredom and habit were identified as common reasons for prolonged social media usage.
- The relationship between satisfaction and addiction was explored through scatter plot analysis.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world structured datasets.
- Data cleaning and preprocessing using Pandas.
- Performing exploratory and statistical data analysis.
- Using groupby operations and aggregations.
- Creating meaningful visualizations using Matplotlib and Seaborn.
- Comparing patterns across different demographic and behavioral groups.
- Interpreting data and communicating analytical findings.

## 🚀 Future Enhancements

- Build machine learning models to explore addiction risk prediction.
- Perform sentiment analysis on social media content.
- Develop interactive dashboards using Power BI or Tableau.
- Explore user segmentation based on social media usage patterns.

## 📁 Repository Structure

```text
Social-Media-Behavior-and-Addiction-Patterns/
│
├── README.md
├── FINAL_EDA.ipynb
│
└── dataset/
    └──Social Media.csv

*This project was completed as part of my First Semester Project Based Assessment.*
