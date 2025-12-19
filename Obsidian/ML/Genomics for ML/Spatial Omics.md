Spatial Transcriptomics (RNA expression levels)
*** Spatial methods exist also for proteome, genome and chromatin accessibility

Advantages of spatial omics over single-cell technologies
-spatial omics technologies on average are more expensive
+can measure many many more cells (e.g 20M cells in a tissue) than sc
+Spatial technologies place the information about gene expression of different cells in a spatial context

#### Histological images
Old-school spatial analysis: **just look at the tissue**
Gold standard approach is staining the tissue with hematoxylin and eosin (H&E) and looking at the stained tissue through a microscope
**Nuclei are highlighted in purple, whereas** **cytoplasm is highlighted in pink**
This gives us morphological information (how the cells look), but to get a more detailed description, we need to know what processes are going on in the cells – proteins and RNA
- Still a part of many more complex spatial profiling methods

### Multi-cell resolution spatial omics
All transcripts in a predefined area (spot) are measured. We get the aggregated expression of all cells in captured area
Coverage of these methods is typically transcriptome-wide (all 20k genes)
*examples* 10X Visium and slide-seq
### Single-cell resolution spatial omics
2 types:
1. Image molecular features of single cells at their exact position
	- *examples* IMC, multiplexed IHC methods e.g. CODEX
	- measure limited feature space (only some proteins) and can be **expensive**
	- targeted experiments - we choose which targets to profile
2. Capture spots on the scale of single-cell (as in multi-cell resolution, spots are way smaller)
	- *examples* Visium HD or slide-seqV2
	- Measure full transcriptome, but suffer from low capture efficiency
	- Untargeted experiments – we get the full RNA space
### Sub-cellular resolution spatial omics
Positions of individual molecules are captured, typically through single-molecule imaging
*examples* Xenium and MERFISH
$ $ $ $
Often, we anyways want to look at the data from the single-cell perspective
→ We segment individual cells from sub-cellular data

#### Spatial data analysis approaches
You can do whatever you do with single-cell data, it's just single-cell data with space.
You can also do bunch of other things
• Spatial domain analysis (today)
• Cellular neighborhood analysis (additional reading)
• Spatial deconvolution (for multi-cell resolved methods; additional reading)
• Imputation of unmeasured features (for imaging-based methods; additional reading)
• Alignment with other modalities (next week)
• Identification of spatially variable genes (additional reading)
• Spatial mapping of scRNA-seq data (today)

#### Spatial domain analysis 
Curse of dimensionality as in scRNA-seq, but here we also have spatial context
→ can use this as a covariate for clustering

**SpaGCN**: Integrating gene expression, spatial location and histology (H&E images) to identify spatial domains
→ they introduce Z dimension representing color space from H&E images

Graph Neural Networks (GNN): **Neural networks specifically designed to work with graph-structured data**. In each layer, information from each node is passed on to neighboring nodes
Original Network → Embedding Space
- simplest kind of GNN: Graph Convolutional Network (GCN)

GCN → ReLu → Iterative clustering → Spatial domains
Iterative clustering = unsupervised training of GCN
Step 1. Initialize clusters with Leiden clustering in gene space
Step 2. GCN parameters and cluster centroids updated to minimize L = KL(P || Q) -- so that big clusters dont dominate the cluster assignment

#### Spatial mapping of scRNA-seq data
Spot-resolution spatial data (like Visium) ++ not that expensive ++ transcriptome-wide
scRNA-seq data ++ not that expensive ++ transcriptome-wide
Single-cell resolved spatial data -- very expensive, and also currently no full genomic resolution!! but can be derived from prev two :)

We want to be able to map scRNA-seq data to corresponding locations in space using Visium as a guide
**→** This will give us a spatial map of individual cells with **full** resolution **in coordinate and genomic space**

**scDOT**: optimal transport for mapping senescent cells in spatial transcriptomics

since 2022: ***magic*** OPTIMAL TRANSPORT!!

these assays are destructive: scRNA-seq, scATAC-seq, scHi-C sooo you cannot measure (repeated) all of them on the same cell. 
But what you can do is you can take multiple different slices of the same tissue and measure all of these modalities on these slices. Since they're slices of the same tissue, you assume that they are similar enough. But you don't know how to match each of these cells to one another.

Simple notions of transport
**→** Nearest neighbour matching: most naive approach
**→** One-to-one matching: one set is some permutation of the another set !!! if the cardinalities of two sets are different, cant be used -- this is normally the case in biological data...
**→** Transportation plans: a natural generalization of permutations 

Evaluating transport cost
Computational complexity of exact solutions is high → need to approx: low-rank approx!

**scDOT** 
first task:
deconvolution of Visium spots to get avg gene expression for each cell types
reconstruct for each spot
Y (spatial transcriptomics) = P (cell proportions to be estimated) S (signature matrix from scRNA-seq)

second task:
mapping of single cells to spatial locations
chosen distance: cosine distance
evaluate which transport plan is the optimal one

*** smart part: do these two tasks in tandem, deconvolution informs spatial mapping
Simultaneous deconvolution and spatial reconstruction