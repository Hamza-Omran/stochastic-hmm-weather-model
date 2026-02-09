# Hidden Markov Model – Weather State Prediction (Python)

An **academic implementation of a Hidden Markov Model (HMM)** trained using the **Baum–Welch (Forward–Backward EM) algorithm** to infer hidden weather states from observable environmental signals.

**Context:** Stochastic Processes – University Coursework (2024)  
**Type:** Team Project  
**Domain:** Probabilistic Models · Time Series · Statistical Learning

---

## Project Overview

This project implements a **discrete Hidden Markov Model** to learn and predict **hidden weather states** based on sequences of observable measurements.

The model captures:
- Temporal dependencies between hidden states
- Probabilistic relationships between states and observations
- Uncertainty inherent in stochastic systems

The focus is on **correct probabilistic modeling, numerical stability, and interpretability**, rather than large-scale prediction.

---

## Problem Formulation

### Hidden States
- Sunny  
- Cloudy  
- Rainy  

### Observations
- Temperature  
- Humidity  
- Wind Speed  

### Objective
Given a sequence of observations, learn:
- Initial state distribution (π)
- State transition matrix (A)
- Emission probability matrix (B)

using **unsupervised learning** via the **Baum–Welch algorithm**.

---

## Core Algorithms Implemented

### 1. Forward–Backward Algorithm

- Computes likelihoods of partial observation sequences
- Uses **scaling coefficients** to avoid numerical underflow
- Forms the probabilistic backbone of EM optimization

### 2. Baum–Welch (Expectation–Maximization)

**E-Step**
- Computes:
  - γ (state occupation probabilities)
  - ξ (state transition expectations)

**M-Step**
- Updates transition and emission matrices
- Applies **Laplace smoothing (α = 0.1)** for robustness

### 3. Convergence Control

- Log-likelihood–based stopping criterion
- Training stops when:
  - Δ log-likelihood < 1e-6  
  - or max iterations reached (100)

---

## Architecture

The implementation follows a **clear probabilistic pipeline**:

- Observation preprocessing
- Scaled forward pass
- Scaled backward pass
- Expectation computation (γ, ξ)
- Parameter re-estimation (A, B, π)
- Convergence monitoring
- Visualization & analysis

Each component is modular and independently verifiable.

---

## Results & Learned Dynamics

### Model Validity
- All probability distributions are normalized
- Transition and emission matrices satisfy stochastic constraints
- Log-likelihood increases monotonically during training

### Interpretable Patterns
- Sunny shows moderate self-persistence
- Cloudy acts as a transitional state
- Rainy typically transitions through Cloudy before Sunny

These patterns align with intuitive meteorological behavior.

---

## Visual Analytics

The project includes a rich visualization suite:

- State transition diagram
- Transition probability heatmap
- Emission probability visualization
- State probability evolution over time
- Confusion matrix
- Initial vs trained parameter comparison
- Interactive prediction vs observation plots

Visualizations serve both **validation** and **interpretability** purposes.

---

## Technology Stack

- **Language:** Python  
- **Libraries:**
  - NumPy (numerical computation)
  - NetworkX (state graphs)
  - Matplotlib & Seaborn (static visualization)
  - Plotly (interactive plots)

---

## Engineering Focus

This project emphasizes:
- Probabilistic modeling
- Stochastic process theory
- Numerical stability in EM algorithms
- Interpretability of learned parameters
- Clean scientific code structure

It is designed as a **theoretical + applied probabilistic modeling project**, not a black-box ML system.

---

## Limitations

- Small training sequence (20 observations)
- Discrete emission space
- First-order Markov assumption
- Time-invariant parameters

---

## Possible Extensions

- Larger and real-world meteorological datasets
- Continuous-emission HMMs (Gaussian HMM)
- Out-of-sample evaluation
- Seasonal or non-stationary models
- Higher-order or hierarchical HMMs

---

## Documentation

The repository includes:
- Mathematical derivations
- Algorithm explanations
- Visualization outputs
- Training diagnostics

---

**Status:** Completed academic project  
**Scope:** Probabilistic modeling & stochastic processes  
**Type:** Algorithmic implementation (Python)
