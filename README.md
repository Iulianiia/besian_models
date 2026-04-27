# 🌦️ Bayesian Weather Modeling

This project implements several **Bayesian Network models** to analyze and predict weather conditions based on observed data.

It includes:
- construction of different network hierarchies
- estimation of Conditional Probability Distributions (CPDs)
- exact and approximate inference
- comparison of model predictions

---

## 🧠 Bayesian Networks

A **Bayesian Network** is a probabilistic graphical model that represents dependencies between variables.

- **Nodes** represent variables (e.g., weather, wind, precipitation)
- **Edges** represent conditional dependencies
- Each node is associated with a probability distribution

These models allow reasoning under uncertainty and support probabilistic predictions.

---

## 📊 Conditional Probability Distribution (CPD)

Each variable is described by a **Conditional Probability Distribution**.

- If a variable has no parents → it follows a **marginal distribution**
- Otherwise, probabilities are computed as:

$$
P(X \mid Y) = \frac{\text{count}(X = x, Y = y)}{\text{count}(Y = y)}
$$

If a parent configuration does not appear in the data, a **uniform distribution** is used to ensure valid probabilities.

---

### 🔧 Laplace Smoothing

To avoid zero probabilities for unseen events:

$$
P(X \mid Y) = \frac{\text{count}(x, y) + 1}{\text{count}(y) + k}
$$

Where:
- \( k \) is the number of possible states of \( X \)

---

## ⚙️ Inference Methods

### Exact Inference — Variable Elimination

Computes probabilities by eliminating irrelevant variables.

- `query()` → returns marginal or conditional distributions  
- `map_query()` → returns the most probable assignment (MAP)

---

### Approximate Inference

Used when exact inference becomes too expensive.

#### Forward Sampling
Samples variables in topological order to estimate distributions.

#### Rejection Sampling
Generates samples and keeps only those matching given evidence.

#### Likelihood Weighting
Fixes evidence variables and weights samples based on likelihood.

---

## 📈 Correlation Analysis

A **correlation matrix** is used to identify relationships between variables and guide the network structure.

### Pearson Correlation Coefficient

Measures linear dependency:

$$
\rho_{X,Y} = \frac{\text{cov}(X, Y)}{\sigma_X \sigma_Y}
$$

- \( \rho \approx 1 \): strong positive correlation  
- \( \rho \approx -1 \): strong negative correlation  
- \( \rho \approx 0 \): no linear relationship  

---

### Partial Correlation

Measures dependency between two variables while controlling for others.

Useful for identifying **direct relationships** in the network.

---

## 🏗️ Model Design

Multiple Bayesian models are constructed with different hierarchies.

- CPDs are estimated using frequency counts (`crosstab`)
- Probabilities are normalized to ensure valid distributions
- Missing combinations are handled using uniform distributions

The hierarchy is guided by:
- correlation analysis
- domain knowledge (e.g., temperature and wind as root variables)

---

## 📊 Model Evaluation

Several metrics can be used to evaluate model performance:

- **Confusion Matrix** — compares predicted vs actual classes  
- **ROC Curve** — evaluates classification performance  
- **k-Fold Cross-Validation** — estimates generalization ability  
- **Spherical Payoff** — evaluates probabilistic predictions  
- **Bayesian Information Criterion (BIC)** — balances fit and complexity  

---

## 🚀 Summary

This project demonstrates:
- building Bayesian Networks from data  
- handling uncertainty with probabilistic models  
- comparing different network structures  
- applying both exact and approximate inference methods  