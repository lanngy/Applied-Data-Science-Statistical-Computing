# Applied-Data-Science-Statistical-Computing

This repository contains academic projects focusing on statistical simulations and large-scale data analysis using Python, R, and SQL.

1. Metropolis-Hastings Algorithm (Simulation)
   
Tools: Python (NumPy, Matplotlib), R (Base R)

We simulated a hiker exploring a mountain defined by the function $f(x)=0.5 e^{-|x|}$.

Methodology: 10,000 steps simulation to generate random samples following a specific distribution.

Key Finding: Convergence (R-hat < 1.05) was achieved with step sizes above 0.1. Small step sizes led to poor exploration.

Visualizations: Includes Histograms and Kernel Density Estimation (KDE) to compare samples against the true distribution.

2. Flight Delay & Diversion Analysis (1987–1996)

Tools: SQL (SQLite), Python (pandas, sklearn), R (tidyverse, caret)

2a. Optimal Flight Times

Goal: Identify patterns to minimize arrival and departure delays.

Results: Across a decade of data, early morning flights (before 8:00 AM) on Saturdays or midweek (Tuesday/Thursday) were consistently the most punctual.

Technical Note: Analysis was performed using SQL queries for data aggregation and then visualized in Python/R.

2b. Impact of Plane Age

Analysis: Attempted to link flight data with manufacturing years via TailNum.

Finding: Due to data limitations in the 1987–1996 era (DOT reporting standards), technical delays were often not recorded separately. The analysis suggests that total delays were driven by external factors like air traffic control rather than aircraft age alone.

2c. Predicting Flight Diversions (Logistic Regression)

Modeling: Built a Logistic Regression model to predict the probability of a flight being diverted.

Main Predictor: Distance remained the most stable positive predictor of diversions ($coeff \approx 0.25$ to $0.30$).

Carrier Impact: Analyzed how specific airlines (e.g., AA, UA, DL) influenced diversion rates over time using a heatmap of coefficients.
