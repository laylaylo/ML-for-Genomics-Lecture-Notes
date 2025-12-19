Single cell methods exist also for DNA, chromatin and proteome (Lecture 10)

There are about 400-500 different cell types in the human body
• Also, some cells are found to be in transition between cell types
• Transcriptional state changes during the cell cycle

Human tissues are mosaics of different cell types, differentiated from just one embryonic cell

Number of single cells that one can profile in one experiment grows **~exponentially**

Single cell RNA sequencing (scRNA-seq) protocol 
To allow quantification of gene expression of single cell, we need to add a **cell-specific** **barcode** to each molecule (difference from bulk RNA-seq protocol)
In the **10x** Genomics Chromium platform (most popular sc technique in 2023), the barcode is added by using gel beads coated with a unique oligo sequence
- Reads with unique UMIs (unique molecular identifier) are counted
- Low quality putative cells are removed
- Silent genes (or sometimes genes with low SD) are removed

Pecularities of Single-cell Data
- low num of reads per transcript generate high technical noise
- In single cells experiments, a transcript could have 100-1,000 reads in one technical replicate but 0 counts in another (==dropout affect==)
- *scRNA-seq*: **zero-inflated distribution**!

used in many biological fields
![[BroadAppOfSc.png]]

### Visualization
1. PCA
	- deterministic
	- linear transformation of data
	- useful to understand whether we have batch effects
2. t-SNE 
	- non-deterministic
	- non-linear transformation of data (gradients)
	- highlights grouping
	- uses KL divergence to match distributions among similarities in low & high dim
3. UMAP
	- non-deterministic
	- non-linear transformation of data (gradients)
	- highlights grouping
	- slightly better conserves global distances between clusters than t-SNE, much faster
	- uses Cross Entropy to match distributions among similarities in low & high dim
4. SIMLR
before visualization normalized & scale (to remove library size bias) !! by CPMR , CPKR + log-norm
### Embedding
Visualization can be also done on the cell embeddings dicovered with autoencoder-based methods or foundational models (scGPT, scFoundation)

Application of autoencoder-based methods:
- Discover biologically meaningful latent embeddings (data integration, clustering) ie get rid of batch effects - CVAE
- Data imputation (removal of dropouts) - VAE

Autoencoder with linear activation function w squared error --> PCA
Variational autoencoder --> A way to regularize the latent space, makes latent space smooth, and ensure that the latent space has good properties that enable generative process

can help with imputation as well!
Zero Inflated Negative Binomial (ZINB)
VAE + add ZINB distribution of read counts into the picture (to the loss func)
scVI method
### Imputation of dropout effects
kNN-smoothing (simple idea, approx from neighbours)
MAGIC method (uses PCA, random walk among neighbours, small t --> over-smoothing & large t --> removing signal so need to find a sweet spot)

Application of imputed data improves accuracy of:
- unsupervised clustering
	- Overall score ~ (ARI + median Silhoutte)/2
- differential expression
- pseudotemporal trajectory analyses

After imputation, visualization map gets messy. So imputation helps for some downstream tasks, but you don't want to use them every time (not for visualization!).

The decision about whether to **apply imputation or not**, and the **imputation method** to choose should rely on the further application of the imputed read counts
### Batch correction
scRNA-seq presents **technical challenges** to analyze
**Technical factors** that might **influence** gene expression include
• Laboratory conditions
• Cell state
• Choice of reagent
• Personnel differences
• Time of the day / year
• Instruments used

Batch correction should be applied from MAGIC!!
Everything that you do to your data introduce bias, so think what you're doing and decide on their order!

Two flavors of the output: corrected gene expression (regression-based models) OR low-dimensional cell embeddings (others)

**Regression-based models:**
- Linear models
- Linear mixed models (limma)
- Bayesian Framework - negative binomial dist. (ComBat-seq)
--> estimate batch effect parameters --> calculate "batch-free" distributions --> adjust data (find quantile from original dist and take this quantile from batch free dist.)

**Dimensionality reduction based models**:
- PCA based methods, perform Maximum Diversity Clustering (Harmony) --> ppl use a lot this one!
- CCA based methods (Seurat)
- integrative Non-negative Matrix Factorization (iNMF) (LIGER) 
It operates on lower dimensions, so it's harder to get direct adjusted gene expression.

**Deep learning based models**:
- AE
	 a penalty can be added to loss func (MMD: Maximum-mean discrepancy or HSIC: Hilbert Schmidt independence criterion)	
- Conditional VAE
	 add batch labels to input and expect to see them in latent space
	 examples: scVI, scVAE
  - Transformer-based foundational models
	 usually encoder-based, can be encoder-decoder based
	 examples: scGPT, scFoundations

scoring by bio conservation
### Clustering 
Identify groups of cells with similar expression
A group = cell type or cell state

Cell **types** represent the **function of a cell**
• Immunological cells (_e.g._ T cell, Natural Killer cell, Macrophage…)
• Functional cells (_e.g._ epithelial cells, mesenchymal cells, …)
• Diseased cells (_e.g._ cancer malignant cell, …)

Cell **states** represent the **more labile current situation** of a cell and can often be represented as a **gradient**
• Cell cycle (_e.g._ G2M, S, …)
• Immunological activation (_e.g._ resting NK cell, …)
• Functional groups (_e.g._ generalist cells vs specialist at a task, …)
• Transient developmental stages (_e.g._ neural crest migration, …)

Classic clustering methods:
- K-means
- Gaussian mixture models
- Spectral clustering
- Density-based clustering
- Hierarchical clustering

##### Challenges in clustering
1. Curse of dimensionality
	-  Very high-dimensional data (~20,000 protein-coding genes, ~60,000 if all transcripts taken into consideration)
		- processing data, select ~3,000 highly variable genes
2. Rare cell types & Variability of cell type identity (transitioning cells)
	- Unequal size of clusters
3. Large number of cells
	- Algo needs to scale well
4. Inherently noisy data
	- **Drop-outs** influence similarity potentially spuriously
5. Unwanted sources of variation
	- Batch

Community detection based: Leiden (update on Louvain) clustering
*** Results of Leiden agrees  UMAP

SOTA: **Leiden / Louvain clustering**
Modularity metric: counts edges within edges and normalizes it with edges in network. --> optimize for modularity to get very nicely connected communities
hyperparameter: resolution (how big the classes)
instead of setting how many classes you want, you set resolution

Leiden proposed probabilistic merging of communities to overcome disconnected communities problem.
### Differential gene expression (DGEX)
It enables us to find genes characteristic of cell types or states
(Which **genes** drive the observed differences?)

Need to perform statistical test to compare distributions! --> t-test (or many others.. Wilcoxon.. choose from benchmark)

Outlook for differential gene expression analysis
• **False positives** in single-cell data
• **Limitations** of the clustering → differential gene expression → marker discovery
	• When cells are drawn from a **continuum** rather than discrete groups (Lecture 9)
• Using **multi-omics data** to gain better understanding of the different groups (Lecture 10)
### Gene Set Enrichment Analysis (GSEA)
What genes do? How they affect cell behavior

==Signaling pathways==:
Ligand-receptor → Cascade of protein post-translational modifications → Activation of pathway-specific transcription factors

GSEA is used to find links between a set of differentially expressed genes and known pathways.

GSEA: Marker genes (from DGEX) -- Prior knowledge
Statistical test!!
### Cell type annotation
without doing GSEA
by cell types -- easy
by cell state -- much more difficult

Marker-based (GSVA, GSEA) versus Reference based methods (scmap)

Annotating by cells (too few transcripts, big variability) -- can use GSVA
Annotating by clusters (less noise) -- can use GSEA

### Trajectory analysis
What?
- Finding developmental trajectories of cells
Why?
- Understand how cells develop into their final type and how they acquire their functions
- Understand biological mechanisms which drag differentiation
How?
- Manifold learning (idea similar MAGIC, UMAP)
- Graph algorithms

Underlying biological intuition:
-  During organism development (cell differentiation) or as a response to an external stimulus (such as drug) cells gradually change their transcriptional state
- *example*: Differentiation of human hematopoietic cells from *pluripotent stem cell*  (==pluripotent==: having the potential to become many things)
- Transcription factors control cell differentiation trajectories
- Cell programming: Yamaka cocktail (4 TFs): Well-differentiated cell types can be reprogrammed to the pluripotent state
- (In Vivo) Cell programming: Cancer cells to Dendritic cells

Building developmental trajectories: mapping cells to “*pseudotime*”:
- Pseudotime does not need to resemble cell’s age.
- Every trajectory has its own pseudotime.

Manifold learning approaches
##### PHATE: Visualizing Structure and Transitions in High-Dimensional Biological Data
PCA, t-SNE, UMAP may not highlight the cell differentiation trajectories. Issue disconnected clusters
uses **metric MultiDimScaling**: Match distances in high dim (go to low dim from hi dim by preserving distance)
similar to MAGIC (random walk among neighbourhoods)
Q: Why not use the original distances in the multi-dimensional space?
A: They don't correspond to trajectories in manifold. So use manifold based approaches.

Graph based methods
##### Monocle
one of *the most popular* methods for trajectory inference in the scRNA-seq field

Builds a **minimum spanning tree** on the data projected into lower dimensions, the tree diameter (the longest path) corr' pseudotime.
The minimum spanning tree doesnt need to be unique.
to find MST: Kruskal's algorithm, Prim's algo, Boruvka's algo
reducing dimensionality: **ICA**
to find the diameter: DFS, BFS

v2: Reversed Graph Embedding (RGE), PCA 
**Underlying hypothesis**: in some latent space cells of the same type should form dense clusters; these clusters should be connected with paths representing intermediate cell states.

**drawback**: Monocle assumes that all your data is part of a single trajectory and always outputs tree like structure.

##### PAGA
PCA, MDS, Louvain clustering, connects clusters to tree, random walk
could be an ==exam paper==

extension of PAGA with velocity of cell --> TIVelo

There is still a gap between the ground truth and best performing model (PAGA) !!!

### Spatial data or other sc-omics