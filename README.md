
# The Limitations of Imperfect Outlier Warnings in AI-Assisted Decision-Making

**Authors:** Kourosh Ghaffar and Vinayak Bagdi  
**University:** University of California, San Diego  
**Course:** DSC 291 – Interpretability and Explainability in Machine Learning  
**Quarter:** Fall 2026

## Project Overview

This project investigates the effectiveness and limitations of automated outlier warnings in AI-assisted decision-making. We examine whether unusual observations can be used to identify significant prediction errors and how imperfect warning systems affect error detection performance.

Our project builds on Poursabzi-Sangdeh et al. (2021), *Manipulating and Measuring Model Interpretability*, particularly their fourth experiment involving warnings that direct users' attention toward unusual observations.

Original paper: https://doi.org/10.1145/3411764.3445315

## Research Question

How effectively can automated outlier warnings identify significant model prediction errors, and what are the limitations of relying on imperfect warning systems?

## Dataset

We use the California Housing dataset available through scikit-learn. The dataset contains 20,640 observations and eight numerical input features describing California census block groups.

Dataset link:
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html

The dataset is automatically downloaded by the notebook using `fetch_california_housing()`. No manual dataset download is necessary. An internet connection is required for the initial download.

We divide the dataset into training, validation, and testing sets using a 60/20/20 split.

## Methodology

Our experiments consist of the following:

- Train a linear regression model to predict median housing values.
- Define significant prediction errors using the 90th percentile of validation errors.
- Use Isolation Forest to identify unusual observations.
- Compare automated warnings against random, perfect, and no-warning baselines.
- Evaluate nine different contamination thresholds.
- Conduct 1,000 randomized baseline trials.
- Simulate imperfect warning systems across 49 combinations of false positive and false negative rates.
- Perform sensitivity analysis using alternative definitions of significant prediction error.

## Key Results

### Prediction Model Performance

| Metric | Result |
|---|---:|
| Mean Absolute Error | $53,375.66 |
| Root Mean Squared Error | $74,473.13 |
| R² | 0.5955 |
| Significant Error Threshold | $111,525.71 |
| Significant Prediction Errors | 383 |

### Warning System Comparison

| Warning System | Warnings | Detected Errors | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| No Warnings | 0 | 0 | 0.0000 | 0.0000 | 0.0000 |
| Random Warnings | 407 | 33 | 0.0811 | 0.0862 | 0.0835 |
| Isolation Forest | 407 | 61 | 0.1499 | 0.1593 | 0.1544 |
| Perfect Warnings | 383 | 383 | 1.0000 | 1.0000 | 1.0000 |

### Main Findings

- Isolation Forest detected approximately 60.5% more significant errors than random warnings on average across 1,000 random trials.
- At the initial warning threshold, Isolation Forest missed 84.07% of significant prediction errors.
- Increasing warning frequency improved recall but introduced substantially more false warnings.
- False positives had a particularly large effect on warning performance because significant prediction errors were relatively uncommon.
- Identifying unusual inputs is not equivalent to identifying unreliable predictions.

## Repository Contents

| File | Description |
|---|---|
| Jupyter Notebook (.ipynb) | Complete experimental code, results, tables, and visualizations |
| requirements.txt | Python dependencies |
| README.md | Project documentation and reproduction instructions |
| .gitignore | Excludes unnecessary Python files |

## Installation and Reproducibility

### Software Environment

The experiments were conducted using:

- Python 3.13.14
- NumPy 2.3.4
- Pandas 2.3.3
- Scikit-learn 1.8.0
- Matplotlib 3.10.7

### Step 1: Clone the Repository

```bash
git clone https://github.com/kouroshghaffari/imperfect-outlier-warnings.git
cd imperfect-outlier-warnings
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Experiments

1. Open the Jupyter Notebook included in the repository.
2. Restart the kernel and run all cells in order.
3. Allow scikit-learn to download the California Housing dataset if necessary.
4. Compare the generated results with the recorded notebook outputs and the results reported above.

Fixed random seeds are used throughout the experiments to support reproducibility. Minor numerical differences may occur across software environments.

All experimental tables and figures are generated directly within the notebook.

## Limitations

Our experiments evaluate the computational effectiveness of automated warning systems rather than their effects on human behavior. We do not conduct a human user study.

The experiments are also limited to a single dataset, prediction model, and train-validation-test split. Future work could investigate alternative warning mechanisms, additional datasets, and the effects of imperfect warnings on human decision-making.

## Conclusion

Automated outlier warnings provide useful but limited information about prediction reliability. Although Isolation Forest performs better than random warnings, it fails to identify most significant prediction errors at the initial warning threshold.

Our findings suggest that automated warnings should be used as supplementary tools for prioritizing review rather than as guarantees of prediction accuracy.

## References

Poursabzi-Sangdeh, F., Goldstein, D. G., Hofman, J. M., Wortman Vaughan, J., & Wallach, H. (2021). Manipulating and Measuring Model Interpretability. CHI.

Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. IEEE International Conference on Data Mining.

Pace, R. K., & Barry, R. (1997). Sparse Spatial Autoregressions. Statistics & Probability Letters.

Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research.

## AI Usage Disclosure

We used ChatGPT to assist with developing the experimental methodology, writing Python code, interpreting experimental results, identifying relevant literature, drafting and revising the research paper, and preparing repository documentation. The experimental results were obtained by executing the code in our Jupyter Notebook.
