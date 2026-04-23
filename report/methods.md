# Methods

## Analysis Pipeline

### Quality Control & Preprocessing
Spots were filtered based on total UMI counts (5,000–35,000), mitochondrial gene percentage (<20%), and minimum gene detection (10 cells). Expression data was normalized to 10,000 counts per spot, log-transformed, and the top 2,000 highly variable genes were selected using the Seurat v3 method.

### Dimensionality Reduction & Clustering
PCA was performed on HVGs (50 components), followed by KNN graph construction (k=15, 40 PCs) and UMAP embedding. Leiden clustering was applied at multiple resolutions (0.1–2.0) to assess sensitivity. Cluster quality was evaluated using silhouette scores in PCA space.

### Image Analysis (Notebook 02)
Fluorescence images were processed with Gaussian smoothing and watershed segmentation on the DAPI channel. Image features were extracted at multiple scales (1x, 2x) including summary statistics, histograms, and GLCM texture features. Image-based clustering was compared to gene-based clustering using Adjusted Rand Index (ARI).

### Spatial Statistics (Notebook 03)
Spatial neighbor graphs were constructed using Delaunay triangulation. Neighborhood enrichment was tested via 1,000 permutations of cluster labels. Spatial autocorrelation was measured using both Moran's I (global) and Geary's C (local) statistics. Ripley's L function was used to assess spatial clustering significance. Ligand-receptor interactions were tested using the CellPhoneDB/OmniPath database.

### Single-Cell Analysis (Notebook 04)
Synthetic Xenium data (10,000 cells, breast tumor microenvironment) was generated with spatially structured cell populations. Delaunay-based spatial graphs enabled degree distribution analysis, centrality scoring, and cell-level neighborhood enrichment. Cell type proportion maps were created using a 15×15 spatial grid.

### Software
All analyses were performed in Python using Scanpy (v1.9+), Squidpy (v1.2+), and scikit-learn.
