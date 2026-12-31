# Multilevel Monte Carlo Methods for Option Pricing

Project seminar at RPTU Kaiserslautern-Landau by Vandana Vinod and
Bhimashankar Kanagil, supervised by Prof. Dr. Ralf Korn.
Based on M. B. Giles, "Multilevel Monte Carlo methods" (2013),
arXiv:1304.5472.

## Features
- Standard, two-level, multilevel and adaptive Monte Carlo
- Euler-Maruyama and Milstein discretizations
- European, Asian, lookback, digital and barrier options
- American options (Longstaff-Schwartz with MLMC)
- Correlated two-asset baskets and antithetic coupling
- Interactive dashboard with ipywidgets

## Results (European call, Milstein)
- Estimated rates: alpha = 0.99, beta = 1.97, gamma = 1.00
  (theory: 1, 2, 1)
- At accuracy target 0.05, MLMC needed about 7.5x less work than
  standard Monte Carlo; at 0.8, standard Monte Carlo was cheaper
- 13 of 13 validation checks pass

## Run
pip install numpy pandas scipy matplotlib ipywidgets jupyter
jupyter notebook mlmc_option_pricing.ipynb
