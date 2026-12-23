# Apoidea Nesting – Soil Characteristics and Nest Distribution

**Associated publication:**

Title: To be added

Authors: To be added

Journal: To be added

Year: To be added

DOI: To be added

## Workflow

### 0. Environment Preparation
- Install and load the required R packages.
- Create folders for figures and results.
- Import the nesting, soil and metadata datasets from the Excel file.
- Define a colour palette for the bee species.

### 1. Soil Plots
- Generate  plots of nest locations and physicochemical properties for each site and species.
- Save individual plots as PDF files.

### 2. Nest Distribution
- Analyse nest spatial patterns grouped by site and species.
- Apply Ripley’s K function to assess spatial clustering and uniformity.
- Use Monte Carlo simulations and the MAD test to evaluate spatial patterns.
- Summarise clustering results, including the number of nests, p-values and clustering distances.
- Generate faceted plots of spatial pattern curves.

## Required Files

- `Nesting-Data.xlsx` – Excel workbook containing three sheets:
  - `Nests`: nest coordinates and associated species and site information.
  - `Soil`: soil characteristics, including hardness, pH, total nitrogen, total organic carbon and texture.
  - `Metadata`: additional metadata.

## Output

The script automatically creates two folders:

- `figures/` – PDF plots of nest spatial distributions, soil characteristics, soil texture and nest clustering.
- `results/` – Excel file (`Clustering_results.xlsx`) containing the spatial clustering analysis results.

## Requirements

The script uses the following R packages:

- **Data management:** `openxlsx`, `readxl`, `writexl`, `dplyr`, `tidyr`, `purrr`
- **Spatial analysis:** `spatstat`
- **Visualisation:** `ggplot2`, `viridis`, `ggtern`
- **Utilities:** `beepr`, `here`

Missing packages are automatically installed when the script is run.

## Contact

Andrea Ferrari: a.ferrari.research@gmail.com

## Citation

If you use this script, please cite:

[Add citation here]
