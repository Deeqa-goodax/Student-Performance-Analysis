
# Student Performance Analysis

## Project Overview

This project explores student performance data to identify relationships between academic results and factors such as attendance, study hours, previous scores, tutoring, parental involvement, and sleep duration.

The project uses Python for data cleaning, transformation, exploratory data analysis, and visualization. Power BI is used to develop an interactive dashboard for communicating the main findings.

## Project Objectives

- Inspect and understand the dataset.
- Identify and handle missing values and unusual records.
- Clean and transform the data.
- Create additional analytical features.
- Explore factors associated with exam scores.
- Present findings through Python visualizations and a Power BI dashboard.
- Provide practical recommendations based on the analysis.

## Dataset

The original dataset contains:

- **6,607 rows**
- **20 columns**

The data includes academic, personal, family, and school-related factors, with `Exam_Score` as the outcome variable.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab
- Power BI Desktop

## Project Workflow

1. Project setup and data loading.
2. Dataset inspection.
3. Exploratory data analysis.
4. Data-quality assessment.
5. Data cleaning.
6. Data transformation and feature engineering.
7. Exploratory visualizations.
8. Business-question analysis.
9. Findings and recommendations.
10. Power BI dashboard development.
11. Final reporting and project documentation.

## Data Cleaning and Preparation

The initial data-quality assessment identified 235 missing values:

| Column | Missing values |
|---|---:|
| Teacher_Quality | 78 |
| Parental_Education_Level | 90 |
| Distance_from_Home | 67 |
| **Total** | **235** |

Categorical missing values were handled using an `Unknown` category where appropriate. Missing `Distance_from_Home` values were filled using the median.

All 6,607 records were retained. An exam score of 101 was flagged for review rather than silently removed.

## Feature Engineering

Six additional analytical columns were created:

- `Study_Group`
- `Attendance_Group`
- `Performance`
- `Tutoring_Status`
- `Study_Attendance_Profile`
- `Score_Above_100`

The transformed dataset contains **6,607 rows and 26 columns**.

## Key Findings

- Overall average exam score: **67.24**.
- Attendance correlation with exam score: **0.581**.
- Study hours correlation with exam score: **0.445**.
- Average score for the Excellent attendance group: **70.16**.
- Average score for the Low attendance group: **62.41**.
- Average score for the Very High study group: **68.72**.
- Average score for the Low study group: **62.63**.

Attendance and study hours showed the strongest positive numerical relationships with exam scores among the numerical factors examined.

Correlation does not establish causation.

## Python Analysis

The Python analysis included:

- Exam score distribution.
- Performance category counts.
- Average scores by study group.
- Average scores by attendance group.
- Average scores by parental involvement.
- Average scores by tutoring status.
- Sleep-hour comparisons.
- Study-hours versus exam-score scatter plot.
- Correlation analysis and heatmap.

## Power BI Dashboard

The Power BI report contains two pages.

### Page 1 — Student Performance Overview

- Total Students
- Average Exam Score
- Average Attendance
- Average Study Hours
- Performance Distribution
- Average Exam Score by Performance
- Exam Score Distribution
- Gender, School Type, Study Group, and Attendance Group slicers

### Page 2 — Performance Factors

- Strongest Factor
- Attendance Correlation
- Study Hours Correlation
- Average Exam Score by Attendance
- Average Exam Score by Parental Involvement
- Average Exam Score by Tutoring Status
- Average Exam Score by Study Group
- Average Exam Score by Sleep Hours
- Study Hours versus Exam Score scatter plot

## Recommendations

1. Encourage regular student attendance.
2. Promote consistent and effective study habits.
3. Strengthen communication between families and schools.
4. Evaluate tutoring programs using student progress over time.
5. Investigate additional factors that may influence academic outcomes.

## Project Files

The repository should contain the following deliverables:

```text
Student-Performance-Analysis/
│
├── data/
│   ├── Student_Performance_Factors.csv
│   └── Student_Performance_Transformed.csv
│
├── notebooks/
│   └── Student_Performance_Analysis.ipynb
│
├── powerbi/
│   └── Student_Performance_Dashboard.pbix
│
├── report/
│   └── Student_Performance_Analysis_Report.pdf
│
└── README.md
```

Update the file names in this structure if your actual files use different names.

## Conclusion

This project demonstrates a data analysis workflow using Python and Power BI, from data inspection and preparation to exploratory analysis, visualization, and reporting.

Author 
Deko Ahmed Mohamed
