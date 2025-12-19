there are parallels between multi-model integration and batch correction!!

Single-cell multi-omics: examples of technologies and protocols
![[MultiOmics.png]]
**Multi-omics**: Measurement and analysis of multiple omics data _together_

- Single-cell DNA sequencing: copy number aberrations
- Single-cell RNA sequencing
- Single-cell proteomics: only small num of proteins (several hundreds instead of 20k)
- Single-cell epigenetics: ATAC-seq (chromatin accessibility) , ChIP-seq (histone modifications), hi-C (spatial organization of chromatin) -- not well established

Analyzing multi-omics data together enables **more comprehensive insights into the cell functioning**. Integrated data can be used to better perform such tasks as:
- Cell clustering for discovering (new) cell types
- Cell annotation
- Trajectory inference
- Differential expression testing

Determine the **flow of information** from one level to another and thus help bridge the gap between genotype and phenotype.
Integration of the single-cell data allows:
	• **Imputing** (partially) missing modalities
	• **Translating** between modalities

Many of the single-cell assays destroy the cells in the study (i.e., one can only measure one omics layer per cell)
Some novel technologies (quite expensive $) can capture multiple omics layers simultaneously (2-4 modalities) 

**Matched** versus **unmatched** single-cell cell multi-omics data
**matched** → simultaneous profiling (modalities coming from same cells), much easier 
--expensive and limited to the existing paired technologies
**unmatched** → modalities capture similar cell types but not same cells, i.e., distributions of the cell states across the omics layers are identical, there are challenges
++cheap and one can use any of the available single-cell assays

**Q**: What problem can one encounter when integrating unmatched data?
**A1**: Proportions might not match for different assays. eg scRNA-seq more biased towards smaller cells whereas scATAC-seq reflect similar proportion in general population
**A2**: We don't have **anchors** - i.e., we lack cells that we know are truly the same cell measured across both modalities → Validation is difficult, we don't have the ground truth for anchors

#### **CITE-seq** (**C**ellular **I**ndexing of **T**ranscriptomes and **E**pitopes by **seq**uencing)
Simultaneous (→ matched technique) sequencing of single-cell RNA and surface protein abundance

**Epitope** is the part of a peptide exposed on the cell surface and recognized and bound to by an antibody of immune cells. (every cell expresses it)

The main idea of CITE-seq: add to the pull of RNA molecules, **DNA-barcoded antibodies** (PCR handle + Antibody Barcode + Poly-A tail) recognizing specific cell surface proteins or epitopes.

### **Types of multi-omics data integration**
- **Early**: concatenating raw features (only possible for matched data)
- **Middle**: incorporating transformed modalities into a single representation
- **Late**: combining the results of the analysis carried out on separate modalities

Focusing on **middle integration**
#### **Statistical approaches:**
• **Seurat** is a widely used tool that uses canonical correlation analysis (CCA), mutual
nearest neighbors (MNN), and anchors.

##### **Matched** data integration 
*Weighted nearest neighbors* to explicitly model   the contribution of each modality to each individual cell. Calculates modality weights.
Output can be used as input to UMAP and clustering
1. Construct independent *k nearest neighbor (kNN) graphs* for each modality *individually*
2. Determine *cell modality weights* by assessing the predictive power of the different modalities.
3. Construct the **final WNN graph**
**Output**: new integrated latent space

##### **Unmatched** data integration
Dimension reduction (*CCA*) and identification of anchor correspondences between datasets with mutual nearest neighbors (*MNN*)s. Aligns the modalities based on the distribution of cell states.

*Assumption*: common underlying cell populations
**Requirement** (for Seurat): same dimensionality of the integrated modalities (e.g., both measuring gene-level features)
If the modalities are identical then data integration with Seurat is equivalent to the batch effect correction 
**Output**: modalities integrated into the same initial _n_ dimensions (e.g., a corrected expression matrix)

#### **Deep-learning based approaches:**
• **Autoencoders** provide a very flexible and general framework for representing different data modalities in the same space

Main idea: Cross-modal autoencoders
Encoding modalities into the shared latent space.
Mapping to different modalities with decoders.
Train autoencoders for each modality separately (good that we can design NN specific to each modality which can reflect better) such that their posterior dist. (latent space) match across different modalities.
*Loss* to minimize: Reconstruction loss + Divergence loss (Jensen-Shannon divergence, ~symmetric KL) (+ Anchor loss = incorporate prior knowledge)

##### ENVI (ENvironmental Variational Inference)
Integration of spatial transcriptomics data with snRNA-seq
model: CVAE  that jointly embeds *spatial* and *snRNA-seq* data into a latent space
**Task**: Inference of read counts for targeted approaches like Xenium (up to 5k genes can be measured)
One encoder for both modalities but the condition will tell from which modality is the input.

**Additional constraints** (in the form of prior knowledge) should be added to these models whenever possible to enforce alignments that are biologically accurate
