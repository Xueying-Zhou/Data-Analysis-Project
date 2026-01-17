## Data Overview

This project uses multiple publicly available datasets to replicate and extend *The Gender Gap in Self-Promotion* (Exley & Kessler, 2022).

Raw data files are **not included** in this repository due to licensing and redistribution restrictions.  
All analyses are fully reproducible once the original data are obtained from the sources listed below.

## Data Sources

### 1. Original Experimental Data (Replication)
- **Source**: Harvard Dataverse — Exley & Kessler (2022)
- **Content**: Experimental measures of performance, self-evaluation, and promotion decisions
- **Access**: Open access
- **Format**: `.dta`

These data are used to replicate the paper’s main empirical results and validate consistency with the published findings.

### 2. PIAAC Canada (Extension)
- **Source**: OECD Programme for the International Assessment of Adult Competencies (PIAAC), Cycle 1 — Canada
- **Content**: Standardized numeracy performance, self-reported skill use, education, age, and occupation
- **Access**: Public microdata (user agreement required)
- **Format**: `.csv`

These data are used to examine whether self-promotion patterns observed in experimental settings generalize to working adults in real-world contexts.

## Reproducibility Notes
- All data cleaning, variable construction, and modeling steps are implemented in the provided R scripts.
- Survey-weighted analyses for PIAAC use Balanced Repeated Replication (BRR) weights to ensure valid population inference.
- Random seeds are fixed to guarantee reproducibility of all reported results.

For instructions on obtaining the datasets and reproducing the analysis, please refer to the main `README.md`.
