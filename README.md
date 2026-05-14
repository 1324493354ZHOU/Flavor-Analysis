# Analysis Code

This repository contains Python scripts for data preprocessing, PCA, PLS-DA, grouped bar plots, Tukey HSD tests, and figure export.

## Files

```text
scripts/
  pca_plsda_analysis.py       # PCA, PLS-DA, confusion matrix, four-panel figure
  barplot_compounds.py        # grouped bar plots with SE and Tukey letters
  barplot_indices.py          # grouped bar plots for physicochemical indices
requirements.txt
.gitignore
```

## Installation

```bash
pip install -r requirements.txt
```

## Usage

### PCA and PLS-DA

```bash
python scripts/pca_plsda_analysis.py \
  --input data/example_data.xlsx \
  --sheet Sheet1 \
  --label-column Quality \
  --output output/pca_plsda.png
```

### Grouped bar plots

```bash
python scripts/barplot_compounds.py \
  --input data/example_data.xlsx \
  --sheet Sheet1 \
  --output output/compound_barplots.png
```

### Physicochemical index bar plots

```bash
python scripts/barplot_indices.py \
  --input data/example_data.xlsx \
  --sheet Sheet1 \
  --output output/index_barplots.png
```

## Input format

For `pca_plsda_analysis.py`, the input table should contain one class label column, such as `Quality`, and the remaining columns should be numeric features.

For the bar plot scripts, the first column is treated as the group variable, and the remaining numeric columns are plotted as response variables.

## Notes

Raw data files, local output files, and machine-specific paths are not included in this repository.
