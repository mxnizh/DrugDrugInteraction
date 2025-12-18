# Data Directory

This directory contains all data used in the Drug–Drug Interaction project.

## Folder Structure
- raw/  
  Contains original datasets downloaded from public sources (e.g., DrugBank, TWOSIDES).
  These files are NOT tracked by Git.

- processed/  
  Contains cleaned and transformed data generated from raw datasets.

- splits/  
  Contains train/validation/test splits used for experiments.

## Notes
- Do NOT modify raw data files.
- All preprocessing outputs should go into processed/.
- Data splits must be reproducible.

