# Student Mathematics Performance Analysis

Descriptive statistical analysis of mathematics exam scores across **1,000 students** using **7 variables**. Built with Python — runs instantly with no dataset download required.

## Objective

Identify which explanatory variables influence student performance on mathematics exams, and quantify the relationship between each factor and the final maths score.

## Variables

| Variable | Type | Description |
|---|---|---|
| `sex` | Categorical | Student's sex (male / female) |
| `race` | Categorical | Ethnicity / race group (A–E) |
| `parental_education` | Categorical | Parents' highest education level |
| `prep_course` | Categorical | Whether student completed a preparatory course |
| `math_score` (MAT) | Continuous | Mathematics exam score (0–100) |
| `reading_score` (LEI) | Continuous | Reading exam score (0–100) |
| `writing_score` (ESC) | Continuous | Writing exam score (0–100) |

## Key Results

| Score | Mean | Std Dev |
|---|---|---|
| Mathematics (MAT) | 66.4 | 15.0 |
| Reading (LEI) | 69.0 | 14.7 |
| Writing (ESC) | 67.7 | 15.6 |

| Variable | Finding |
|---|---|
| Sex | Males score slightly higher in maths; females score higher in reading and writing |
| Race / Ethnicity | Group E shows the highest mean maths score |
| Parental Education | Higher parental education correlates with higher scores across all subjects |
| Preparatory Course | Students who completed the course score ~5–7 points higher on average |
| Reading (LEI) | Strong positive correlation with maths score |
| Writing (ESC) | Strong positive correlation with maths score |

## Analysis Performed

- Frequency tables (absolute and relative) for all categorical variables
- Bar charts for categorical variable distributions
- Histograms for continuous score variables (MAT, LEI, ESC)
- Box plots and distribution comparisons: MAT × Sex, Race, Parental Education, Prep Course
- Scatter plots with regression lines: MAT × LEI and MAT × ESC
- Pearson correlation matrix across all numeric scores

## Tools & Libraries

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-grey?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-grey?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-grey)
![Seaborn](https://img.shields.io/badge/Seaborn-grey)

## How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook student_performance.ipynb
```

> The notebook generates a synthetic dataset (N=1000) with realistic distributions mirroring the original Kaggle dataset — no file download needed.
> Original dataset: [Students Performance in Exams — Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
