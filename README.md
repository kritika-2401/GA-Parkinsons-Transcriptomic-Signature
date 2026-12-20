# Genetic Algorithm-Based Selection of a Compact Transcriptomic Signature for Parkinson's Disease

## Project Overview

This repository contains the Python implementation of a genetic algorithm-based computational pipeline for selecting and evaluating a compact peripheral blood transcriptomic signature for Parkinson's disease (PD).

The pipeline includes gene prefiltering, genetic algorithm-based feature selection, feature-selection stability assessment, nested cross-validation, external validation, functional enrichment analysis, and sex- and age-stratified analyses.

## Analysis Workflow

1. Gene expression data retrieval and sample-label auditing.
2. Data preprocessing and gene filtering.
3. Variance and statistical significance-based gene prefiltering.
4. Genetic algorithm-based feature selection.
5. Multi-seed stability assessment using Jaccard and Kuncheva indices.
6. Consensus gene panel construction.
7. Nested cross-validation using:
   - Random Forest
   - Support Vector Machine
   - Logistic Regression
8. External validation using an independent GEO dataset.
9. Functional enrichment analysis using GO, KEGG and Reactome.
10. Sex- and age-stratified performance and interaction analyses.

## Datasets

The analysis uses publicly available gene expression datasets from the NCBI Gene Expression Omnibus (GEO):

- **Discovery dataset:** GSE99039
- **External validation dataset:** GSE72267

Dataset accessions are provided so that the expression data can be retrieved from GEO. Raw expression datasets are not redistributed in this repository.

GEO: https://www.ncbi.nlm.nih.gov/geo/

## Software and Dependencies

The analysis was developed in Python using Google Colab.

Main packages:

- Python
- NumPy
- Pandas
- GEOparse
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- GSEApy

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## Running the Analysis

1. Open `GA_Parkinsons_Colab_code.ipynb` in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells sequentially.
4. The notebook retrieves the GEO datasets and performs the analysis.
5. Results and generated tables/figures are saved in the `results` directory.

The notebook includes configuration parameters for the genetic algorithm, cross-validation, preprocessing and enrichment analysis.

## Reproducibility

The analysis uses fixed random seeds and documented configuration settings for reproducibility. Results should be interpreted in the context of the dataset characteristics, preprocessing strategy and validation design.

## Code Availability

The complete analysis code is publicly available in this GitHub repository.
