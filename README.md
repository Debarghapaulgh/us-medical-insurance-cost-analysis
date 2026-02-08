# US Medical Insurance Cost Analysis

This project explores factors associated with higher medical insurance charges using core Python and descriptive statistical analysis.

## Dataset
The analysis uses the `insurance.csv` dataset, which contains demographic, lifestyle, and regional information along with individual insurance charges.

## Factors Analyzed
- Smoking status
- Age
- Body Mass Index (BMI)
- Geographic region
- Number of dependent children
- Sex

## Methodology
- Analysis performed using core Python only (no pandas or NumPy)
- Group-wise comparisons using medians to account for skewed cost distributions
- Descriptive and comparative exploratory analysis

## Key Findings
- Smoking status shows the strongest association with higher insurance charges.
- Age and BMI are moderately associated with insurance costs, with higher values corresponding to higher typical charges.
- Geographic region shows modest variation in costs.
- Sex and number of dependent children show relatively weak associations.

## Limitations
- The analysis identifies associations, not causal relationships.
- Interactions between multiple variables were not examined.
- BMI is a simplified proxy for physical health and may not capture individual differences.
- Results may not generalize beyond the population represented in the dataset.

## Conclusion
Health and lifestyle factors appear to play a more significant role in insurance cost variation than demographic or geographic characteristics. This project demonstrates how structured exploratory analysis can yield meaningful insights using minimal tooling.
