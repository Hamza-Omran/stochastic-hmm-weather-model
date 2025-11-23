# Hidden Markov Model – Summary - 2024

## Academic Context

This repository contains a team project developed for the **Stochastic Processes** course (2024). The project implements a Hidden Markov Model (HMM) for weather state prediction using the Baum–Welch algorithm. The model learns transition and emission probabilities for three hidden weather states (Sunny, Cloudy, Rainy) from a sequence of discrete observations (Temperature, Humidity, Wind Speed). The implementation includes numerical scaling for stability, Laplace smoothing, and a complete suite of visual analytics.

---

## 1. Project Overview

**Course:** Stochastic Processes
**Project Type:** Team Project
**Goal:**
Train an HMM to learn weather transition patterns and predict hidden states from observation sequences using the Forward–Backward Expectation–Maximization algorithm (Baum–Welch).

**Hidden States:** Sunny, Cloudy, Rainy
**Observations:** Temperature, Humidity, Wind Speed
**Training Length:** 20 observations
**Algorithm Features:**

* Scaled forward-backward computation
* Laplace smoothing (α = 0.1)
* Convergence detection using log-likelihood change

---

## 2. Methodology

### Forward–Backward Algorithm

The forward pass computes probabilities up to each time step; the backward pass computes probabilities of future observations. Scaling coefficients are used to maintain numerical stability.

### Expectation–Maximization

* **E-Step:** Computes γ (state probabilities) and ξ (transition expectations).
* **M-Step:** Updates the transition (A) and emission (B) matrices using regularized counts.

### Convergence

Training stops when the log-likelihood change is less than 1e-6 or after 100 iterations.

---

## 3. Results

### Model Validation

The trained model satisfies all probability constraints:

* Initial state distribution sums to 1
* Rows of the transition matrix sum to 1
* Rows of the emission matrix sum to 1

### Learned Patterns

* Sunny exhibits moderate persistence and transitions primarily to Cloudy.
* Cloudy serves as an intermediate state between Sunny and Rainy.
* Rainy typically transitions to Cloudy before returning to Sunny.

---

## 4. Visualizations

Included visual outputs:

* State transition diagram
* Confusion matrix
* Transition probability heatmap
* Emission probability visualization
* State probability evolution over time
* Comparison of initial vs. trained parameters
* Interactive prediction vs. observation plot

---

## 5. Technical Implementation

### Stability and Regularization

Scaling techniques prevent underflow during probability multiplication.
Laplace smoothing ensures robust parameter estimates even with limited data.

### Tools Used

* NumPy
* NetworkX
* Matplotlib
* Seaborn
* Plotly

---

## 6. Key Findings

* The algorithm converges reliably with valid probability distributions.
* The model learns meaningful weather transition patterns.
* Visualizations confirm effective learning and accurate sequence predictions.
* The model displays stable and interpretable internal behavior.

---

## 7. Limitations and Future Work

### Limitations

* Training data limited to 20 observations
* Only three discrete weather states
* Assumes first-order Markov property
* Time-invariant parameters

### Possible Extensions

* Use larger, seasonal datasets
* Introduce continuous-emission HMMs
* Perform out-of-sample validation
* Integrate real meteorological data
* Explore higher-order or hierarchical HMM variants

---

## 8. Conclusion

This team project demonstrates a full Hidden Markov Model implementation for the Stochastic Processes course. The system successfully applies the Baum–Welch algorithm to learn meaningful transition and emission structures from limited data. With strong numerical stability, clear visualizations, and interpretable results, this project forms a solid foundation for more advanced probabilistic modeling and forecasting applications.
