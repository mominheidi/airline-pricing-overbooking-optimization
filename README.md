# Airline Pricing and Overbooking Optimization

**Dynamic Programming | Revenue Management | Monte Carlo Simulation | Risk Analytics**

Graduate Team Project – The University of Texas at Austin  
McCombs School of Business | MS in Business Analytics

## Project Overview

This project explores how airlines can optimize ticket pricing and overbooking decisions to maximize expected discounted profit while managing passenger displacement costs and operational risks.

The analysis uses dynamic programming, stochastic probability modeling and Monte Carlo simulation to compare alternative airline pricing and overbooking strategies.

## Business Problem

Airlines face uncertainty in ticket demand and passenger arrivals. Selling additional tickets can increase revenue but may also result in passenger upgrades, denied boarding and compensation costs.

The objective is to determine an optimal pricing and overbooking policy that balances profitability and operational risk.

## Key Results

| Metric | Result |
|---|---:|
| Expected Profit Without Overbooking | $40,654.29 |
| Expected Profit With 5 Extra Seats | $41,886.16 |
| Optimal Fixed Policy Profit | $42,134.62 |
| Flexible Policy Profit | $42,139.89 |
| Optimal Fixed Overbooking Limit | 9 seats |
| Profit Improvement Over No Overbooking | 3.64% |
| Simulations per Policy | 20,000 |

All profit figures represent expected discounted profit per flight under the specified model assumptions.

## Business Recommendation

The optimal fixed overbooking policy increases expected discounted profit by $1,480.33 per flight compared with a no-overbooking strategy.

The flexible policy provides only an additional $5.27 in expected profit per flight.

Under the modeled assumptions, the fixed policy captures nearly all the financial benefits of the flexible policy while offering a simpler booking-limit rule.

However, both policies produce substantial denied-boarding risks. Customer satisfaction, regulatory requirements and reputational costs should be considered before real-world implementation.

## Methodology

- Dynamic programming and backward induction
- Bellman equations
- Stochastic demand modeling
- Binomial passenger arrival distributions
- Expected discounted profit optimization
- Fixed and flexible overbooking policy comparison
- Monte Carlo simulation
- Operational risk analysis
- Data visualization

## Simulation Results

| Risk Metric | Fixed Policy | Flexible Policy |
|---|---:|---:|
| Coach Overbooking at Departure | 80.9% | 81.8% |
| Flights With Denied Boarding | 69.1% | 70.9% |
| Average Passengers Denied Boarding | 2.23 | 2.34 |
| Average Overbooking Cost | $984.71 | $1,034.81 |
| Discounted Profit Standard Deviation | $933.66 | $943.36 |

These results are based on 20,000 simulated booking seasons for each policy.

## Visual Results

### Optimal Overbooking Policy

Comparison of expected discounted profit across different overbooking limits.

![Expected Profit by Overbooking Limit](results/expected_profit_by_limit.png)

### Fixed vs. Flexible Overbooking Strategy

Comparison of the financial performance of fixed and flexible booking policies.

![Policy Comparison](results/fixed_vs_flexible_policy.png)

### Profit Distribution

Monte Carlo simulation results illustrating expected profitability and financial uncertainty.

![Profit Distribution](results/profit_distribution.png)

### Overbooking Risk and Cost Analysis

Evaluation of the trade-off between additional ticket revenue and passenger displacement costs.

![Overbooking Risk and Cost](results/overbooking_risk_and_cost.png)

### Denied Boarding Analysis

Assessment of passenger displacement risks under alternative overbooking strategies.

![Denied Boarding](results/denied_boarding.png)

### Booking Trends

Analysis of booking behavior over the selling period.

![Booking Trends](results/booking_trends.png)


## My Contribution

- Developed and analyzed a dynamic programming model for airline ticket pricing and overbooking.
- Modeled passenger arrival uncertainty using binomial probability distributions.
- Calculated expected passenger upgrade and denied-boarding costs.
- Applied backward induction to determine optimal pricing decisions.
- Validated model results using forward policy evaluation.
- Collaborated on the overall policy comparison and business analysis.

## Technology Stack

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Business Applications

The analytical techniques demonstrated in this project are applicable to:

- Revenue management
- Dynamic pricing
- Capacity optimization
- Inventory management
- Financial risk modeling
- Supply chain optimization
- Data-driven business decision-making

## Repository Contents

- `Final Project2_Group3.ipynb` — Complete team project, optimization models, simulation and analysis.
- `Heidi Project2_Group3.ipynb` — Individual dynamic programming analysis.
- `requirements.txt` — Python dependencies.

## Getting Started

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Open the notebooks in a Jupyter-compatible environment to explore the optimization models, simulation results and visualizations.

## Project Attribution

Collaborative graduate project completed by Group 3 as part of the Dynamic Optimization course at UT Austin McCombs School of Business.

All team members are acknowledged for their respective contributions.

## Disclaimer

This project is an academic simulation based on specified pricing, demand, capacity and passenger arrival assumptions. Results are not based on actual airline operational data.
