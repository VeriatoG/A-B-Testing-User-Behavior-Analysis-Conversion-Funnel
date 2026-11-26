# A/B Testing & User Behavior Analysis

## Conversion Funnel and Experimental Analysis

**Project Type:** Exploratory Data Analysis & A/B Testing

This project analyzes user behavior in a food products application, exploring the purchasing journey and evaluating the impact of an experimental interface change. The analysis combines conversion funnel metrics, A/A testing, and A/B testing to investigate user engagement and differences between experimental groups.

## Project Workflow

1. **Data Preparation:** Inspect event logs, standardize columns, convert timestamps, and filter incomplete data.
2. **Event Analysis:** Explore user activity and application usage.
3. **Conversion Funnel:** Analyze the journey from the main screen to successful payment and identify user drop-off.
4. **A/A Testing:** Compare control groups 246 and 247 to validate their consistency.
5. **A/B Testing:** Compare experimental group 248 with each control group and with the combined controls.
6. **Statistical Validation:** Apply the Bonferroni correction to account for multiple hypothesis tests.

## Key Findings

- The main drop-off occurs between the main screen and the offers screen, with a conversion rate of 61.9%.
- 81.3% of users move from the offers screen to the cart.
- 94.8% of users move from the cart to successful payment.
- Overall, 47.7% of users who viewed the main screen completed the purchasing journey.
- The A/A test showed similar behavior between the two control groups.
- Initial A/B comparisons showed a difference in one event, but no statistically significant differences remained after applying the Bonferroni correction.

## Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Statsmodels · Jupyter Notebook

## Repository Structure

```text
ab-testing-user-behavior-analysis/
├── README.md
└── ab_testing_user_behavior_analysis.ipynb
