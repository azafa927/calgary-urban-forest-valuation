# Calgary Urban Forest Valuation

## Project Overview

A predictive analytics project using Python and multiple linear regression to estimate missing asset values for public trees in Calgary.

The project supports urban forestry asset management, capital budgeting and municipal financial planning.

## Business Question

Can the appraised value of public trees be estimated using their physical characteristics, species, maturity, condition and heritage status?

## Technical Stack

- Python 3.12
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Analytical Methodology

1. Data exploration and quality assessment
2. Data cleaning and missing-value handling
3. Feature engineering and categorical encoding
4. Baseline model development
5. Simple linear regression
6. Multiple linear regression
7. Model evaluation using MAE, RMSE and R²
8. Estimation of missing tree asset values

## Model Evaluation

The analysis compares three approaches:

- Mean baseline model
- Simple linear regression
- Multiple linear regression

Detailed model performance, visualizations and asset valuation estimates are available in the analytical notebook.

## Repository Structure

| Directory | Description |
|---|---|
| notebooks/ | Complete analytical notebook |
| assets/ | Analytical visualizations |
| data/ | Dataset acquisition instructions |
| requirements.txt | Python dependencies |
| CONTRIBUTORS.md | Project team attribution |

## Getting Started

Clone the repository and create a Python 3.12 virtual environment.

Install the required dependencies using:

`python -m pip install -r requirements.txt`

Follow the instructions in `data/README.md` to obtain the dataset.

Open `notebooks/tree_asset_valuation.ipynb` and execute the notebook using the configured Python environment.

## Limitations

- Predictions are planning estimates, not certified asset appraisals.
- Historical appraisal practices may introduce bias.
- Regression coefficients represent associations rather than causal relationships.
- Model performance may vary with different dataset snapshots.

## Data Source

City of Calgary Open Data — Public Trees.

## Contributors

Originally developed as a collaborative DATA 410 academic project at SAIT.

See CONTRIBUTORS.md for project team attribution and portfolio adaptation details.