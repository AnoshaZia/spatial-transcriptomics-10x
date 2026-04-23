# Spatial Transcriptomics Analysis

**Anosha Zia** — Advanced Computing for Bioinformatics

An end-to-end spatial transcriptomics analysis covering Visium (spot-level) and Xenium (single-cell) platforms using Python. Emphasizes method comparison, quantitative evaluation, and reproducibility.

## Overview

Spatial transcriptomics preserves the physical location of gene expression measurements within tissue, enabling analysis of tissue architecture, cell neighborhoods, and spatial gene regulation. This project implements a complete analysis pipeline across five notebooks, progressing from quality control to advanced spatial statistics.

## Structure

```
st-genomics-analysis/
├── notebooks/
│   ├── 01_qc_pipeline.ipynb              # QC, normalization, multi-resolution clustering
│   ├── 02_fluorescence_analysis.ipynb     # Image features, channel correlation, ARI
│   ├── 03_spatial_statistics.ipynb        # Spatial graphs, Moran/Geary, Ripley's L
│   ├── 04_xenium_singlecell.ipynb         # Single-cell spatial, degree distribution
│   └── 05_advanced_analysis.ipynb         # Resolution sensitivity, gene modules
├── results/                               # Generated figures per notebook
├── data/
│   └── README.md
├── report/
│   └── methods.md
├── requirements.txt
└── README.md
```

## Notebooks

| # | Topic | Platform | Key Analyses |
|---|-------|----------|-------------|
| 01 | QC & Clustering | Visium | Joint QC, multi-resolution Leiden, marker genes |
| 02 | Fluorescence | Visium | Channel correlations, ARI scoring, multi-scale features |
| 03 | Spatial Stats | Visium | Neighborhood enrichment, Ripley's L, Moran vs Geary, L-R |
| 04 | Single-Cell | Xenium | Delaunay graphs, degree distribution, proportion maps |
| 05 | Advanced | Visium | Resolution sensitivity, spatial-transcriptional correlation |

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

Or open directly in [Google Colab](https://colab.research.google.com/) — each notebook installs dependencies in the first cell.

## Dependencies

scanpy, squidpy, anndata, matplotlib, seaborn, scikit-learn, scipy, pandas, numpy, leidenalg

## References

- Wolf et al. (2018). SCANPY. *Genome Biology*, 19:15
- Palla et al. (2022). Squidpy. *Nature Methods*, 19:171-178
- 10x Genomics — Visium and Xenium platform documentation
