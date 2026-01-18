cat > README.md << 'EOF'
# Portfolio Optimization (Overfitting Analysis)

## Overview
This project does not apply machine learning to portfolio optimization. Instead, it uses a portfolio optimization framework to examine the critical issue of overfitting within traditional machine learning models.

Portfolio optimization is a general tool for allocating limited resources under uncertainty. While this can be applied to many real-world problems, this project focuses on constructing a portfolio of risky assets due to data availability. We then use this process to explore overfitting in linear regression models.

## Introduction
Portfolio optimization extends beyond stock trading. It can be used for:
1. Allocating limited time, energy, and money to maximize personal well-being.
2. Distributing marketing budget across channels to maximize impact.
3. Optimizing hiring budgets to build the best team.
4. Balancing resources between research & development and daily operations.

In this project, we focus on constructing portfolios of risky assets and examining overfitting in linear regression.

## Project Structure
1. Introduce portfolio optimization with a two-asset example.
2. Generalize to multiple assets using matrix representation.
3. Transform the optimization problem into a linear regression.
4. Analyze portfolio from a regression perspective → LASSO and Ridge portfolios.
5. Experimental setup and implementation details.

## Methodology
### Minimum Variance Portfolio
Using Markowitz’s mean-variance framework, we minimize portfolio risk:

min w^T Σ w
subject to w^T 1 = 1


where Σ is the covariance matrix.

### Estimation of Σ
The covariance matrix is estimated using historical data. However, this often leads to severe overfitting and poor out-of-sample performance.

### Rolling Window Backtesting
A rolling-window approach is used to generate portfolio returns. The model is trained using the previous 126 trading days, then tested on the next day, repeating this process for the full test period.

### Sharpe Ratio
The primary evaluation metric is the **Sharpe ratio**, which measures risk-adjusted returns:

Sharpe Ratio = mean(returns) / std(returns)


### Regression Perspective
The portfolio optimization problem can be reformulated as a linear regression:

min α,β ||y − (α + Xβ)||^2


where y = R w_EW and X = R N.

### Regularization
Because we have more features than observations, overfitting occurs. We apply regularization:

- **LASSO**  
  `min ||y − (α + Xβ)||^2 + λ1 ||β||1`

- **Ridge**  
  `min ||y − (α + Xβ)||^2 + λ2 ||β||2`

Then convert β into portfolio weights using:

w = w_EW − Nβ


## Dataset
- 100 Portfolios Formed on Size and Operating Profitability (Daily)
- Use only the second dataset section.
- Values represent percentage points.

## Coding Structure
- Use a rolling window loop.
- For each window:
  1. Construct y and X
  2. Train models
  3. Convert β to portfolio weights
  4. Record validation performance

## Results Summary
| Model | Validation Sharpe | Test Sharpe |
|------|------------------|-------------|
| EW | 0.0164 | 0.1206 |
| MV | -0.1321 | 0.0467 |
| LASSO | 0.0376 | 0.2228 |
| Ridge | 0.0421 | 0.2073 |
| Elastic Net | 0.0596 | 0.2025 |

## Conclusion
Regularization within the minimum variance framework produces more stable portfolios with better risk-adjusted returns. LASSO, Ridge, and Elastic Net outperform both EW and MinVar strategies.
EOF
