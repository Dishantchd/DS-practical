# Practical 12: Metropolis Algorithm and Deterministic Model

## 📌 Overview
This practical demonstrates two important concepts in statistical modelling and data analysis using Python:

- **Part A: Metropolis Algorithm** – Implements the Metropolis algorithm to estimate the probability of getting heads when a coin is flipped.
- **Part B: Deterministic Model** – Builds a mathematical model to analyse and predict sunspot cycles using historical data.

## 🎯 Objectives
- Understand and implement the Metropolis algorithm.
- Generate samples using Markov Chain Monte Carlo (MCMC).
- Understand the effect of step size on acceptance rate.
- Build a deterministic mathematical model.
- Fit a model using least squares optimization.
- Evaluate model performance using RMSE and R-squared.
- Generate future predictions using the fitted model.

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Google Colab / Jupyter Notebook

## 📂 Practical Implementation

### Part A: Metropolis Algorithm

**Problem Statement:**

A coin is flipped 30 times and produces 21 heads. The objective is to estimate the probability (p) of getting heads using the Metropolis algorithm.

**Target Function:**

\[
P(p) \propto p^{21}(1-p)^9
\]

**Implementation Steps:**
1. Define the target probability function.
2. Start with an initial probability value.
3. Generate a new proposal using normal random noise.
4. Accept or reject the proposal based on the acceptance probability.
5. Repeat the process for 10,000 iterations.
6. Remove the first 500 samples as burn-in.
7. Compare the sampled distribution with the exact Beta(22, 10) distribution.

**Results:**
- Total iterations: 10,000
- Burn-in samples: 500
- Acceptance rate: 63.5%
- Sampled mean: 0.6933
- Exact mean: 0.6875
- Sampled standard deviation: 0.0798
- Exact standard deviation: 0.0807

**Effect of Step Size:**

The experiment tests different step widths (0.01, 0.1, 0.5 and 3.0).

- Small step sizes produce higher acceptance rates but slower movement.
- Large step sizes produce lower acceptance rates.
- Moderate step sizes provide a better balance between movement and acceptance.

### Part B: Deterministic Model

**Problem Statement:**

Build a deterministic mathematical model to analyse historical sunspot data and predict future sunspot activity.

A deterministic model produces the same output for the same input.

**Mathematical Model:**

\[
count(t)=A\sin^2\left(\frac{\pi(t-t_0)}{P}\right)
\]

Where:
- A = Peak height
- P = Cycle length in years
- t0 = Starting year
- t = Time in years

**Implementation Steps:**
1. Load the sunspots dataset using Pandas.
2. Convert the date column into datetime format.
3. Extract years and sunspot counts.
4. Define the deterministic cycle model.
5. Estimate parameters using least squares optimization.
6. Calculate RMSE and R-squared.
7. Visualize observed and predicted sunspot counts.
8. Analyse residuals.
9. Forecast sunspot activity for the next five years.

**Model Results:**

| Parameter | Value |
|---|---:|
| Peak height (A) | 138.19 |
| Cycle length (P) | 10.883 years |
| R-squared | 0.434 |
| RMSE | 47.42 |

**Observations:**
- The model captures the repeating pattern of sunspot cycles.
- It cannot accurately reproduce changes in peak height between cycles.
- Residuals represent the difference between observed and predicted values.
- The model produces identical predictions for identical inputs, confirming its deterministic nature.

## 📊 Visualizations

The practical includes the following visualizations:

1. Metropolis algorithm trace plot.
2. Sampled distribution compared with the exact Beta distribution.
3. Observed versus fitted sunspot cycle.
4. Residual distribution histogram.
5. Five-year sunspot forecast.

## 📦 Installation and Requirements

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib scipy
```

## 📁 Dataset Requirement

For Part B, the notebook requires:

```text
Datasets/
└── sunspots.csv
```

Make sure the dataset is available at the path expected by the notebook.

## ▶️ How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries.
4. Place `sunspots.csv` in the expected dataset directory.
5. Run all cells sequentially.
6. Observe the outputs, graphs and model predictions.

## 📌 Conclusion

This practical demonstrates the difference between probabilistic and deterministic modelling.

The Metropolis algorithm uses random sampling to estimate an unknown probability distribution, whereas the deterministic model uses a mathematical equation to predict sunspot activity.

Both approaches help understand how mathematical and statistical methods can be applied to real-world problems.

---

**Practical:** 12  
**Topic:** Metropolis Algorithm and Deterministic Model  
**Language:** Python  
**Environment:** Google Colab / Jupyter Notebook
