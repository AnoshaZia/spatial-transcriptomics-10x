# Spatial Transcriptomics Analysis with 10x Genomics

**Anosha Zia** — Advanced Computing for Bioinformatics

An end-to-end spatial transcriptomics analysis covering Visium (spot-level) and Xenium (single-cell) platforms using Python. This project implements a complete pipeline across five notebooks, emphasizing method comparison, quantitative evaluation, and biological interpretation.

---

## What is Spatial Transcriptomics?

Traditional single-cell RNA sequencing (scRNA-seq) tells us **which genes** are active in each cell, but it requires physically separating cells from tissue — destroying all information about **where** those cells were located. Spatial transcriptomics solves this by measuring gene expression **in situ**, preserving the physical coordinates of every measurement within the tissue.

This matters because cells don't function in isolation. A tumor cell surrounded by immune cells behaves very differently from one embedded in normal tissue. Brain neurons in the cortex express different genes than those in the hippocampus. Spatial context shapes cell identity, and spatial transcriptomics is the first technology that lets us study this systematically.

### Technologies Used

| Platform | Type | Resolution | How it Works |
|----------|------|-----------|-------------|
| **10x Visium** | Sequencing-based | ~55 µm spots | Tissue placed on a slide with ~5,000 barcoded spots. Each spot captures mRNA from cells above it, which is then sequenced. Each spot contains 1–10 cells. |
| **10x Xenium** | Imaging-based | Single cell | Fluorescent probes hybridize directly to mRNA molecules in intact tissue. The instrument images each probe across multiple cycles to decode transcript identity. Each measurement = one cell. |

---

## Project Structure
spatial-transcriptomics-10x/
├── notebooks/
│   ├── 01_qc_pipeline.ipynb              # QC, normalization, multi-resolution clustering
│   ├── 02_fluorescence_analysis.ipynb     # Image features, channel correlation, ARI
│   ├── 03_spatial_statistics.ipynb        # Spatial graphs, Moran/Geary, Ripley's L
│   ├── 04_xenium_singlecell.ipynb         # Single-cell spatial, degree distribution
│   └── 05_advanced_analysis.ipynb         # Resolution sensitivity, gene modules
├── results/                               # Generated figures organized per notebook
├── data/
│   └── README.md                          # Dataset sources and access instructions
├── report/
│   └── methods.md                         # Formal methods description
├── requirements.txt
└── README.md

---

## Notebook Summaries & Results

### Notebook 01 — QC Pipeline & Exploratory Analysis

**Dataset**: 10x Visium Human Lymph Node (~4,000 spots × ~20,000 genes)

**Objective**: Build a reproducible preprocessing pipeline and understand how parameter choices affect downstream results.

**Pipeline**: Load Visium data → Compute QC metrics (total counts, genes detected, MT%) → Filter low-quality spots → Normalize (CPM + log1p) → Select 2,000 HVGs → PCA → KNN graph → UMAP → Leiden clustering → Marker gene analysis

**What makes this analysis unique**:

- **Joint QC scatter plots**: Instead of only histograms, I plot QC metrics against each other (counts vs genes, counts vs MT%). This reveals outlier spots that look normal on one metric but are problematic when viewed jointly. For example, a spot with high total counts but low gene diversity might indicate amplification artifacts.

- **Multi-resolution clustering (0.3, 0.5, 0.8, 1.2)**: Instead of picking one resolution, I compare four and show how cluster count and biological interpretation change. Resolution 0.3 gives ~5 broad regions; resolution 1.2 gives ~12 fine-grained subtypes. This demonstrates that "how many cell types exist" is partly an analytical choice.

**Expected results**: The lymph node shows clear spatial organization — B-cell follicles (CR2+) form distinct clusters, T-cell zones (CD3D+) occupy the paracortex, and collagen (COL1A2+) marks the capsule. Resolution 0.5 best matches known lymph node anatomy.

---

### Notebook 02 — Fluorescence Image Analysis & Channel Correlation

**Dataset**: Squidpy built-in Mouse Brain (DAPI / NEUN / GFAP fluorescence)

**Objective**: Extract biological information from microscopy images and quantitatively compare image-derived vs gene-expression clustering.

**Fluorescence channels**:
- **DAPI** (ch0): Binds DNA → stains ALL nuclei → shows tissue density
- **NEUN** (ch1): Neuron-specific nuclear protein → bright in cortical layers
- **GFAP** (ch2): Glial fibrillary acidic protein → marks astrocytes in white matter

**Pipeline**: Visualize channels → Watershed segmentation on DAPI → Extract multi-scale features (summary, histogram, texture at 1x and 2x) → PCA on image features → Leiden clustering → Compare with gene clusters

**What makes this analysis unique**:

- **Channel correlation matrix**: I compute pairwise correlations between channels. NEUN and GFAP show negative correlation because neurons and astrocytes occupy distinct brain regions — gray matter is neuron-rich, white matter is glia-rich.

- **Adjusted Rand Index (ARI)**: Instead of just visually comparing clusters, I compute the ARI — a statistical measure from 0 (random) to 1 (perfect match). This gives a concrete, reproducible answer to "how much does morphology predict transcriptional identity?"

**Expected results**: NEUN-GFAP anti-correlation confirms known neuron/glia segregation. ARI of ~0.3–0.5 shows moderate agreement — morphology and transcription capture complementary information.

---

### Notebook 03 — Spatial Statistics & Cell Communication

**Dataset**: Squidpy built-in Mouse Brain (H&E stained)

**Objective**: Quantify spatial organization using graph-based statistics and identify molecular communication between tissue regions.

**Pipeline**: Build Delaunay spatial graph → Neighborhood enrichment (1000 permutations) → Co-occurrence across distances → Ripley's L function → Ligand-receptor analysis (CellPhoneDB/OmniPath) → Spatially variable genes (Moran's I + Geary's C)

**What makes this analysis unique**:

- **Ripley's L function**: Goes beyond neighborhood enrichment by testing spatial clustering significance against a random point process, with confidence envelopes. L(d) > 0 = clustered at distance d; L(d) = 0 = random; L(d) < 0 = dispersed.

- **Moran's I vs Geary's C comparison**: Both measure spatial autocorrelation but capture different patterns:
  - **Moran's I** detects smooth spatial gradients (nearby spots have similar values)
  - **Geary's C** is more sensitive to sharp boundaries between expression domains
  - Genes that rank differently on the two metrics often mark tissue compartment boundaries — biologically the most interesting spatial genes.

**Expected results**: Hippocampus and Pyramidal layer show strong neighborhood enrichment (shared boundary). Moran's I and Geary's C largely agree on top spatially variable genes, but some discrepancies reveal boundary-marking genes.

---

### Notebook 04 — Xenium Single-Cell Spatial Analysis

**Dataset**: Synthetic Xenium (10,000 cells × 120 genes) — Breast tumor microenvironment

**Objective**: Demonstrate spatial analysis at single-cell resolution with a biologically motivated tissue model.

**Simulated tissue**: Tumor epithelial core (2,500 cells) surrounded by T lymphocytes (2,000), macrophages (1,200), fibroblasts (1,800), normal epithelium (1,500), and endothelial cells (1,000).

**Pipeline**: Generate synthetic data → QC → Normalize → PCA → UMAP → Leiden → Delaunay spatial graph → Degree distribution → Centrality scores → Neighborhood enrichment → Co-occurrence → Moran's I → Cell type proportion mapping

**What makes this analysis unique**:

- **Breast tumor microenvironment** (not lung cancer): Six cell populations reflect real tumor biology — the interplay between cancer, immune infiltration, and stromal reaction.

- **Degree distribution analysis**: After building the Delaunay graph, I analyze how many neighbors each cell has. Tumor cells in the dense core have high degree (tightly packed); endothelial cells have low degree (sparse, linear arrangement). This reveals tissue architecture from graph topology alone.

- **Cell type proportion heatmap**: A 15×15 spatial grid showing how cell type composition changes across space — from tumor-dominated core to immune periphery to normal tissue margin.

**Expected results**: Tumor cells show strong self-enrichment in neighborhoods. T lymphocytes co-occur with tumor cells (immune infiltration). Proportion maps reveal a clear gradient across the tumor microenvironment.

---

### Notebook 05 — Advanced Analysis

**Dataset**: 10x Visium Human Lymph Node (reprocessed)

**Objective**: Explore methodological questions beyond standard tutorials.

**Analyses**:

- **Resolution sensitivity**: Leiden resolution swept from 0.1 to 2.0. Silhouette score computed at each value to find the optimal clustering — the resolution where clusters are best-separated in PCA space.

- **Spatial vs transcriptional distance**: 3,000 random spot pairs compared on physical distance vs PCA distance. Spearman correlation quantifies how strongly spatial proximity predicts transcriptional similarity.

- **Gene module analysis**: Genes grouped by function (immune: CD/IL/HLA genes; structural: COL/FN/VIM genes) and scored per spot. Reveals spatial domains defined by functional programs rather than individual markers.

**Expected results**: Silhouette score peaks at a specific resolution, suggesting an optimal cluster count. Spatial and transcriptional distances show weak but significant positive correlation, confirming spatial molecular organization.

---

## Key Concepts

| Concept | What it measures |
|---------|-----------------|
| **Moran's I** | Global spatial autocorrelation — are nearby spots similar? |
| **Geary's C** | Local spatial variation — are there sharp expression boundaries? |
| **Ripley's L** | Is the point pattern clustered, random, or dispersed at each distance? |
| **Neighborhood enrichment** | Do specific cluster pairs co-locate more than chance? |
| **Co-occurrence** | How does cluster proximity change across spatial scales? |
| **ARI** | Quantitative agreement between two clusterings (0–1) |
| **Silhouette score** | How well-separated are clusters? Higher = better |
| **Ligand-receptor** | Molecular communication between adjacent cell populations |
| **Delaunay triangulation** | Geometry-based spatial graph connecting natural neighbors |

---

## Setup

### Google Colab (Recommended)
Each notebook installs dependencies in the first cell. Open in Colab and run cells sequentially.

### Local
```bash
git clone https://github.com/AnoshaZia/spatial-transcriptomics-10x.git
cd spatial-transcriptomics-10x
pip install -r requirements.txt
jupyter notebook notebooks/
```

Run in order: 01 → 02 → 03 → 04 → 05

---

## References

1. Wolf FA, Angerer P, Theis FJ. SCANPY: large-scale single-cell gene expression data analysis. *Genome Biology*. 2018;19:15.
2. Palla G, et al. Squidpy: a scalable framework for spatial omics analysis. *Nature Methods*. 2022;19:171-178.
3. Traag VA, Waltman L, van Eck NJ. From Louvain to Leiden. *Scientific Reports*. 2019;9:5233.
4. 10x Genomics — Visium and Xenium platform documentation.

## License

MIT License
