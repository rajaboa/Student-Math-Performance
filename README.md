# Student Mathematics Performance Analysis

Descriptive statistical analysis of mathematics exam scores across **1,000 students** using **7 variables**.

## Objective

Identify which explanatory variables influence student performance on mathematics exams.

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

## Analysis

### Descriptive Statistics

| Score | Mean | Std Dev |
|---|---|---|
| MAT (Mathematics) | 66.40 | 15.04 |
| LEI (Reading) | 69.00 | 14.74 |
| ESC (Writing) | 67.74 | 15.60 |

### Key Analyses Performed

- **MAT × Sex** — box plots and score distributions by group
- **MAT × Race** — mean scores and distributions across ethnic groups
- **MAT × NEP** — impact of parental education level on performance
- **MAT × Prep Course** — effect of preparatory course completion
- **MAT × LEI** — scatter plot + Pearson correlation (reading vs. maths)
- **MAT × ESC** — scatter plot + Pearson correlation (writing vs. maths)
- **Correlation matrix** — across all three continuous score variables

## Tools

- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn

## Dataset

[Students Performance in Exams — Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

## How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
mkdir plots
jupyter notebook student_performance.ipynb
```
