# 📊 Stock Price Monte Carlo Simulator (NumPy)

## Overview
This project implements a **Monte Carlo Simulation model** to forecast future stock prices of **NIFTY 50** using **NumPy vectorization** and **Geometric Brownian Motion (GBM)**.

The objective is to demonstrate how **statistical modeling + high-performance numerical computation** can be applied to solve real-world financial forecasting problems.

---

## Key Features

- Simulates **1000 possible future price paths**
- Forecast horizon: **252 trading days (1 year)**
- Built using **NumPy (vectorized operations)** for high performance
- Generates:
  - Expected price
  - Best-case & worst-case scenarios
  - Confidence intervals (volatility bands)
- Visualizations:
  - Price path simulations
  - Distribution histogram
  - Mean trajectory

---

## 🧠 Methodology

### 1. Data Preparation
- Loaded historical NIFTY 50 data (2000–present)
- Computed:
  - Daily returns
  - Mean (drift)
  - Standard deviation (volatility)

---

### 2. Simulation using Geometric Brownian Motion

The stock price evolution is modeled as:
S(t+1) = S(t) * exp((μ - σ²/2) + σZ)

Where:
- μ = drift (mean log returns)  
- σ = volatility (standard deviation)  
- Z = random variable from standard normal distribution  

---

### 3. Analysis
- Expected future price  
- Worst-case scenario (minimum)  
- Best-case scenario (maximum)  
- 95% confidence interval  

---

### 4. Visualization
- Simulated price paths (1000 trajectories)  
- Histogram of final prices  
- Mean expected trajectory  

---

## 📈 Results

- Expected Price: ~27,892  
- Worst Case: ~18,225  
- Best Case: ~41,504  
- Confidence Interval: Derived from simulation distribution  

> Note: Results are probabilistic and assume constant volatility (limitation of GBM).

---

## 🌍 Real-World Applications

- Portfolio risk analysis  
- Stock price forecasting  
- Quantitative finance modeling  
- Option pricing (foundation of Black-Scholes model)  
- Financial decision-making under uncertainty  

---

## Limitations

- Assumes constant volatility  
- Does not capture sudden market shocks  
- Ignores macroeconomic and geopolitical factors  

---

## Tech Stack

- Python  
- NumPy  
- Pandas  
- Matplotlib  

---

## 📂 Project Structure
stock-price-monte-carlo/
- │── data.csv
- │── monte_carlo_simulator.ipynb
- │── requirements.txt
- │── README.md

---

## ▶️ How to Run

### 1. Install dependencies
pip install -r requirements.txt

### 2. Run the notebook
jupyter notebook Monte Carlo Stock Price Simulation.ipynb

---

## 💡 Key Learning

This project highlights how **NumPy is not just a library**, but a powerful tool to build **scalable, high-performance data science systems**.

It demonstrates the transition from:
➡️ Data Analysis → Statistical Modeling → Real-world Problem Solving

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

---

## Connect

If you found this useful or have feedback, feel free to connect.

---

#DataScience #NumPy #MonteCarlo #MachineLearning #QuantFinance #Python
