# CHX: Protein Synthesis Inhibition and the Loser Effect

Data and analysis code accompanying the manuscript:

**Effects of protein synthesis inhibition and opponent familiarity on loser behaviors in the broad-horned flour beetle, *Gnatocerus cornutus*.**

## Repository Contents

| File | Description |
|---|---|
| `CHX.ipynb` | Jupyter notebook containing the statistical analyses and figure generation code. |
| `CHX_Data.xlsx` | Experimental data used in the analyses. |
| `Figure_1.png` | Figure 1 from the manuscript. |

## Reproducing the Analyses

The analyses were conducted using Python 3.12.2 in a Jupyter notebook. The following Python packages are required:

- numpy
- pandas
- matplotlib
- seaborn
- scipy
- statsmodels
- patsy
- openpyxl

To reproduce the analyses:

1. Download or clone this repository.
2. Install the required Python packages using:

   `pip install jupyter numpy pandas matplotlib seaborn scipy statsmodels patsy openpyxl`

3. Open `CHX.ipynb` in Jupyter Notebook or JupyterLab.
4. Run all cells in order, keeping `CHX_Data.xlsx` in the same directory as the notebook.

## Statistical Analyses

The notebook includes:

- Two-way ANOVA using Type III F-tests with HC3 heteroskedasticity-robust covariance estimates.
- Tests of residual normality and homogeneity of variance.
- Descriptive statistics for each treatment combination.
- Simple-effects contrasts with Holm correction for multiple comparisons.
- Code to generate Figure 1.

The notebook contains saved statistical results and figure output, allowing readers to inspect the analyses directly on GitHub without executing the code.
