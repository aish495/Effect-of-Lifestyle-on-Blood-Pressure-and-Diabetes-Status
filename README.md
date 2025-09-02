 Biostatistics Project: Effect of Lifestyle on Blood Pressure and Diabetes Status

## Project Overview
This project investigates the relationship between lifestyle factors (exercise, diet) and health outcomes such as blood pressure and diabetes. It applies core biostatistical methods including independent t-test, chi-square test of independence, covariance, and correlation.

## Dataset
- 200 synthetic records generated for analysis
- Variables included:
  - Age (years)
  - Gender (Male/Female)
  - BMI (kg/m²)
  - Systolic Blood Pressure (mmHg)
  - Diastolic Blood Pressure (mmHg)
  - Exercise Habit (Yes/No)
  - Diet Type (Healthy/Unhealthy)
  - Diabetes Status (Yes/No)

## Research Questions
1. Does average systolic blood pressure differ between people who exercise vs. those who don’t?  
   - Method: Independent t-test  
   - Null Hypothesis (H0): Mean BP is the same for both groups  
   - Alternative Hypothesis (H1): Mean BP is different between groups  

2. Is diabetes status associated with diet type?  
   - Method: Chi-square test of independence  
   - H0: Diet and diabetes are independent  
   - H1: Diet and diabetes are associated  

3. What is the relationship between continuous variables?  
   - Covariance and correlation between:
     - BMI and systolic blood pressure
     - Age and systolic blood pressure

## Statistical Methods Used
- Independent t-test for comparing means
- Chi-square test for categorical associations
- Covariance for measuring joint variability
- Pearson correlation for standardized relationships

## Key Findings
- **T-test:** No statistically significant difference in systolic blood pressure between exercisers and non-exercisers (p > 0.05).  
- **Chi-square:** Statistically significant association between diet and diabetes status (p < 0.05).  
- **Covariance & Correlation:** Very weak relationships between BMI & systolic BP and Age & systolic BP (correlations close to 0).  

## Tools & Libraries
- Python 3
- pandas
- numpy
- scipy.stats
- matplotlib (optional for visualization)

## How to Run
1. Open the Jupyter Notebook file: `Effect of Lifestyle on Blood Pressure and Diabetes Status.ipynb`
2. Run all cells step by step to:
   - Load the dataset
   - Perform statistical tests
   - Interpret results
   - (Optional) Generate visualizations

## Conclusion
This project demonstrates the use of key biostatistics methods on health-related data. While the dataset is synthetic, the workflow can be applied to real-world clinical or epidemiological datasets for meaningful health insights.