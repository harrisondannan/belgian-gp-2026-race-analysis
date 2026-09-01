# 2026 Belgian Grand Prix: Race Analysis Pack

*Race pace, strategy, and tyre degradation analysis using FastF1 and OLS regression with cluster-robust standard errors — with an emphasis on statistically defensible driver comparisons.*

## Overview

This project analyses the 2026 Belgian Grand Prix using data from the FastF1 API, examining race strategy, corrected driver-car pace, and tyre degradation. A key focus throughout is statistical rigour - every major finding is tested for robustness, and limitations (sample size, multicollinearity, omitted variable bias) are explicitly identified and, where possible, quantified rather than just noted.

## Key Research Questions

1. How did compound choice and stint length shape the finishing order?
2. Controlling for compound, tyre age, and fuel burn, how does each driver-car package's pace compare?
3. How reliable are these comparisons given sample size and confounding variables?

## Structure

- **Part 1: Strategic Execution & Pipeline** — data cleaning, raw pace/consistency (violin plot), race strategy timeline
- **Part 2: Corrected Pace and Degradation** — OLS regression with driver fixed effects, cluster-robust standard errors, and VIF diagnostics
- **Part 3: Statistical Rigour & Limitations** — robustness checks, omitted variable bias, driver-car confounding, and precision caveats
- **Part 4: Key Findings** — direct answers to the three research questions above

## Setup

**Prerequisites:** Python 3.10+ and pip

Dependencies are listed in the notebook's first cell (`pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `fastf1`). Install them with:

    pip install pandas numpy matplotlib seaborn statsmodels fastf1

Run the notebook top to bottom. The first run will download session data via the FastF1 API and cache it locally in your home directory (`~/f1_cache`); subsequent runs will be much faster.

## Data Source

[FastF1 API](https://github.com/theOehrly/Fast-F1)
