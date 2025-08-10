# Quantum-Portfolio-Optimization-with-QAOA
A quantum computing approach to portfolio selection using QAOA, aiming to maximize returns while managing risk.
# Quantum Portfolio Optimization using QAOA

## 📌 Overview
This project applies **Quantum Optimization** techniques to the **Portfolio Selection Problem**, aiming to **maximize returns while controlling risk**.  
The approach models the portfolio problem as a **Quadratic Unconstrained Binary Optimization (QUBO)** problem and solves it using **Qiskit’s Quadratic Approximate Optimization Algorithm (QAOA)**.

By leveraging quantum algorithms, we explore potential computational advantages in solving NP-hard financial optimization problems.

---

## 🎯 Problem Statement
Given a set of assets with historical returns, the goal is to:
- **Maximize portfolio returns**
- **Minimize risk** (measured as portfolio variance)
- Select the optimal combination of assets for inclusion

The challenge is that this is a combinatorial optimization problem, which is computationally expensive to solve classically for large asset sets.

---

## ⚙️ Methodology
1. **Data Preparation**  
   - Load asset price data
   - Compute returns and covariance matrix  
2. **QUBO Formulation**  
   - Binary variables indicate whether an asset is included in the portfolio
   - Objective: maximize returns - (risk factor × variance)  
3. **Quantum Optimization**  
   - Use Qiskit’s QAOA with Aer simulator backend  
4. **Results & Visualization**  
   - Identify selected assets
   - Display covariance heatmaps and portfolio selection plots

---

## 🛠 Requirements
Install the required packages with:

```bash
pip install qiskit==1.2.4 qiskit-aer==0.15.1 qiskit-algorithms==0.3.0 qiskit-optimization==0.6.1 matplotlib pandas seaborn
