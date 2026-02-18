**DESeq2 Results Heatmaps**

Generate top upregulated and downregulated gene heatmaps directly from a DESeq2 results table (no raw counts required).

This repository provides a simple R workflow to:

- Select top N upregulated genes
- Select top N downregulated genes
- Generate heatmaps from log2FoldChange
- Export gene lists as CSV
- Export publication-ready PNG heatmaps

**Input**

A DESeq2 results CSV file containing at minimum:

- log2FoldChange
- padj
- A gene identifier column (e.g., gene, symbol, gene_id, or first column)

Example:

DESeq2_Hnpm20_vs_basal.csv

**Requirements**

R (≥ 4.0 recommended)

Required packages:

- readr
- dplyr
- tibble
- pheatmap

Packages will auto-install if missing.

**Usage**

1. Place your DESeq2 results CSV in the project directory.
2. Open heatmap_Hnpm20.R in RStudio.
3. Run the script from top to bottom.

**Outputs**

The script generates:

- Gene Lists
- top_upregulated_<comparison>.csv
- top_downregulated_<comparison>.csv
- Heatmaps (300 dpi PNG)
- Hnpm20_top_up_heatmap.png
- Hnpm20_top_down_heatmap.png

Heatmaps are based on log2FoldChange values and capped (default ±3) for improved visualization.

**Customization**

Inside the script, you can modify:

N <- 30     # number of top genes
CAP <- 3    # log2FC cap for heatmap scaling


You can also change:

- Clustering options
- Plot dimensions
- Output resolution

**Notes**

This workflow uses DESeq2 results only — normalized counts are not required.
Heatmaps represent effect size (log2FoldChange), not sample-level expression.
PNG export uses macOS Quartz graphics to avoid X11/Cairo dependencies.

**Example Use Case**

Rapid visualization of differential expression results when:

- Counts matrix is unavailable
- Only summary DE results were shared
- You need quick exploratory or presentation-ready plots
