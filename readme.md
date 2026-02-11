# Adaptive conformal inference for heteroscedastic single-cell data

**Author:** Miguel Rosell Hidalgo  
**Context:** Statistical methods for omics data | Portfolio project

## 1. Project overview
One of the main challenges I've encountered when analyzing single-cell data (like CyTOF or scRNA-seq) is that **noise is rarely constant**. It usually scales with signal intensity—a phenomenon known as heteroscedasticity.

Standard uncertainty quantification often ignores this, assuming a constant variance across the board. This leads to intervals that are inefficient: too wide for low-expression genes and dangerously narrow for high-expression markers.

In this project, I implemented **Conformalized Quantile Regression (CQR)**. My goal was to move beyond simple point predictions and generate valid, adaptive prediction intervals that respect the complex variance structure typical of biological datasets.

## 2. Designing the synthetic data
To properly test the robustness of the CQR method, I didn't want to use a "toy" dataset with perfect behavior. I simulated data that mimics the structural properties of gene-protein regulation.

I specifically introduced **heteroscedastic noise** (where variance increases linearly with expression $X$). This was a crucial design choice to replicate the "mean-variance relationship" we struggle with in real transcriptomic counts.

## 3. Why Conformalized Quantile Regression (CQR)?
I chose CQR over standard Split Conformal prediction for a specific reason: **adaptability**.

Standard methods calculate a single, constant error margin for the entire dataset. However, given the heteroscedastic nature of biological data, a "one-size-fits-all" interval would be suboptimal.

Instead, I used **Gradient Boosting Regressors** to estimate the conditional quantiles ($\hat{q}_{\alpha/2}$ and $\hat{q}_{1-\alpha/2}$). This allows the model to learn the "shape" of the uncertainty. Then, I used the calibration set to rigorously "conformalize" these estimates, ensuring statistical validity.

## 4. The calibration step
This is the core of the distribution-free guarantee. I computed **conformity scores** ($E_i$) on the hold-out calibration set.

Intuitively, instead of just measuring the error, this score measures **how much I need to stretch or shrink** my initial quantile estimates to actually cover the true data points. By calculating the $(1-\alpha)$ quantile of these scores, I derive a correction factor that guarantees coverage on new, unseen data.

## 5. Results & visualization
The plot below demonstrates the method applied to the test set.

![Adaptive Conformal Prediction Results](images/results_plot.png)

### Discussion & key takeaways
Looking at the results, the advantage of this approach is clear:

1.  **True adaptivity:** Unlike homoscedastic methods, the intervals form a "trumpet" shape, correctly identifying that higher expression levels carry higher uncertainty.
2.  **Reliability:** We achieved an empirical coverage of **88.00%** on the test set, which is very close to the target of 90%. Given the test set size ($N_{test}=400$), this deviation is within the expected statistical fluctuation, confirming the calibration was successful.

For a bioinformatician, this distinction is critical. It allows us to differentiate between genuine biological heterogeneity and simple technical noise.