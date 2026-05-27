Python and R Fundamentals for Biological Data Analysis

A side-by-side reference repository of common data manipulation, visualization, and statistical analysis tasks implemented in both Python and R, with example problems and solutions.

Status:
In active development. This repository is being built throughout 2026 as part of a computational immunology portfolio. Sections are added as the corresponding skills are developed across a 12-week Python + R learning plan. Target completion: August-September 2026. Until then, this README serves as a planning document for the project's scope and structure. Code, notebooks, and figures will be added as each stage of the analysis is completed.

Purpose:
Unlike the three project-based repositories in this portfolio, this repository serves as a reference library. Each notebook addresses a single task. For example, "load a CSV, filter rows, compute group summaries, and plot" implemented once in Python (pandas + matplotlib/seaborn) and once in R (tidyverse + ggplot2).
The goal is to provide a clear demonstration of language fluency across both ecosystems, with examples that are immediately recognizable to anyone working with biological tabular and high-dimensional data.

Planned Sections:
- Reading and writing data formats: CSV, Excel, FCS, h5ad, RDS
- Data manipulation parity: pandas vs dplyr for filter, select, mutate, group, summarize, join
- Reshaping: wide ↔ long (pd.melt/pivot vs pivot_longer/pivot_wider)
- Visualization parity: identical figures produced in matplotlib/seaborn and ggplot2
- Statistical tests: t-tests, Wilcoxon, ANOVA, linear models, FDR correction in both languages
- Reproducible environments: annotated environment.yml and renv.lock examples
- Common hiccups: indexing differences, factor handling, NA vs NaN, and other places where the languages quietly disagree

How to Use This Repository:
Each topic lives in its own subdirectory, containing:
- A Jupyter notebook (.ipynb) demonstrating the task in Python
- An RMarkdown file (.Rmd) demonstrating the same task in R
- A short README explaining the task and any notes on cross-language differences

When complete, the repository will function as a working bilingual reference for early-career computational biologists.

Background:
I work as a Resource Technologist at the University of Pennsylvania's Institute for Immunology and Immune Health. This portfolio represents independent computational work undertaken in preparation for graduate study in molecular biotechnology.

See also:

cytometry-python ; 
cytometry-r ; 
integrated-cytometry-analysis

License:
MIT — see LICENSE file.
