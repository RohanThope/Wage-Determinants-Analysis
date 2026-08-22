# Wage Determinants: An Econometric Analysis

This project uses OLS regression analysis of wage differences across 526 U.S. workers, estimating the return to education, the shape of the wages-experience profile, and the size of the gender wage gap after controlling for various factors.

## Main Questions

- What is the return to an additional year of education?
- How do wages vary as time goes on?
- How large is the gender wage gap once relevant factors are accounted for?

These three questions assist with the overarching question of "How and why some individuals earn more than others?". 

## Data

`wage1` dataset, with 526 workers from the 1976 U.S. Current Population Survey, accessed via the [`wooldridge`](https://pypi.org/project/wooldridge/) Python package. Variables include hourly wage, years of education, potential experience, tenure with current employer, gender, marital status, race, etc....

## Approach

The outcome variable is **log hourly wage**, because raw wages are right-skewed and wage effects are plausibly multiplicative, meaning the coefficients are approximate percentage differences.

Five specifications were estimated in sequence, allowing coefficient movement to be tracked as controls enter:

| Model | Specification |
|-------|---------------|
| (1) | Education only -> baseline |
| (2) | + experience and experience² |
| (3) | + gender |
| (4) | + tenure, marital status, race -> **final specification** |
| (5) | + education × gender interaction |

Model 4 is preferred on adjusted R² and AIC/BIC. The Model 5 interaction was statistically insignificant, so the simpler specification was retained.

## Findings

**1. Return to education: ~8% per year.** Each additional year of schooling is associated with approximately 8% higher wages, holding experience, tenure, gender, marital status, and race constant. The Model 5 interaction test found no evidence that this return differs by gender.

**2. Diminishing returns to experience.** Wages rise fastest early in a career, with predicted wages peaking around 25 years of experience before declining gently, which consistent with human capital theory. The quadratic term was motivated by the arched pattern visible in exploratory data analysis plots, and by the fact that experience's simple correlation with log wage (0.11) badly understates its importance.

**3. The gender gap narrows substantially under controls.** The raw gap is large: the median man earned roughly 60% more than the median woman. Controlling for education and experience shrinks the gap to ~29%; adding tenure, marital status, and race brings it to **~25%**.

## Robustness

Model 4 was reworked with HC3 heteroscedasticity-robust standard errors. Robust standard errors are marginally larger for most variables, indicating mild heteroscedasticity, but **significance of variables didn't change**. Meaning the conclusions do not depend on the constant-variance assumption. Residual diagnostics (residuals vs fitted, Q-Q plot) show nice residuals aside from a small number of large negative outliers corresponding to below $1/hour wages.

## Caveats

- **Cross-sectional data.** This is a 1976 snapshot; results describe differences *across* workers, not wage trajectories *within* individual careers. The experience profile may partly reflect cohort effects rather than individual wage decline.
- **The unexplained gap is not automatically discrimination.** Occupation and industry are the main factors captured here; the residual ~25% is what the observed variables cannot explain.
- **Observational data.** Not a causal analysis, and that the findings are based on several controls.
- Wages are in 1976 dollars.

## Possible Additions

- A marriage × gender interaction, testing whether the marriage premium is primarily a male phenomenon
- Formal diagnostic tests (Breusch–Pagan, VIF)

## Built with

- Python (pandas, statsmodels, seaborn, and NumPy libraries)

## Skills demonstrated

- Multiple regression with polynomial and interaction terms
- Confounding and omitted variable bias — reasoning about bias direction *before* fitting, then testing the prediction
- Log transformations and correct percentage interpretation (including exact conversion for large coefficients)
- Dummy variable interpretation, including the interaction-model intercept trap
- Model selection via adjusted R², AIC/BIC, and hypothesis testing
- Regression diagnostics and robust standard errors
- Exploratory data analysis and visualization

## Data source

Wooldridge, J. M. *Introductory Econometrics: A Modern Approach*. Data originally from the 1976 U.S. Current Population Survey.
