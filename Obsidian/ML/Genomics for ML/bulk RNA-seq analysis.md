### Learn how to deconvolve mixed transcriptional signals

Bulk RNA-seq profiles the transcriptome of the whole experimental sample: “an average transcriptome across all cells in the sample”

A possible drawback of using bulk RNA-seq in clinics: Analysis of **bulk RNA of a tumor** identifies the predominant cell type and suggests a drug to target it but not other cell types.

**Q**: Can we guess what **kind** of cell types were present in the sample and in which **proportions**?

WHY?: Tumor Microenvironment (TME)
+The composition of tumor microenvironment cells have been found to correlate with prognosis and response to therapy.
+Provides patients with a better suited treatment i.e., use immunotherapy in cancers where it really works and make immunotherapy work where it doesn’t.

Why prefer using bulk RNA-seq to single cell RNA-seq?
because bulk RNA-seq can be *easily* performed in clinics!
- Samples can be *stored for a long time* before preparing for sequencing (if stored properly)
- Bulk RNA-seq is significantly *cheaper* than single cell (sc) RNA-seq

Signal deconvolution | the Cocktail Party Problem

Blind _versus_ guided (supervised) signal deconvolution
Problem statement: **X** ≈ **S**ᐧ P^T
**X** - matrix of bulk expression profiles
**S** - gene expression matrix of genes within each subtype
**P**- matrix of subtype proportions in each sample

unsupervised: ICA, NMF
supervised: regression-based methods, convex-hull based methods

#### Independent component analysis (ICA)
 **_X_** = **_A_** ᐧ **_S_** where **_A_** is mixing matrix, **_S_** is source matrix.
**Goal of ICA**: Assuming **_S_** = **_W_** ᐧ **_X_**, define unmixing matrix **_W_** so that it minimizes the mutual information between independent components **_S_** 
**FastICA**: Maximizing non-gaussianity is equivalent to maximizing the independence)
- ICA is not possible on the mixture of Gaussian sources **_S_**
- Only **one Gaussian source** is acceptable in the mixture
Reminder: A Gaussian random variable has the largest entropy amongst all random variables of equal variance. So to maximize non-gaussianity, need to maximize negative entropy (**negentropy**) 

Preprocessing of X before the deconvolution: Centering (mean -> 0) and Whitening (covariance -> I, uncorrelate inputs)
Use gradient decent to find unmixing matrix **_W_**
--> **not a deterministic** method, algo depends on initialization

##### *Addressing the issue of unknown k*
- The method was tested for _k_ ranging from 1 to 100
- Resulting weights were used as input for patient classification with Random Forests (Predicting gender and metastatic/primary status of a tumor)
- The number of components was set based on the highest classification accuracy

TLDR;
ICA maximizes the independence of sources S through the maximization of their non-gaussianity
Sources and weights *can be negative* (can be normalized after to not to have negativity in gene expression)

#### Non-negative matrix factorization (NMF)
 **_X_** = **_W_** ᐧ **_H_** --> all three are non-negative! (**_W_** is source matrix, **_H_** is mixing matrix)
 ! here no assumption about independence of sources

The optimization can be done using:
• Euclidean update with multiplicative update rules; it is the classic NMF
• Alternating non-negative least squares where the matrices **_W_** and **_H_** are fixed alternatively

--> **not a deterministic** method, algo depends on initialization; decomposition may not be unique

##### *k is defined by the user*
such that:
- the soln is most reproducible
- biologically meaningful

#### Supervised deconvolution methods
**Input:**
• A reference gene expression matrix for marker genes for cell types of interest (i.e., CIBERSORT, EPIC)
• Or scRNA-seq data (i.e., BayesPrism, MuSiC)
• Or a set of marker genes (i.e., CAM, DSA) --> **semi-supervised**

#### CIBERSORT
++Combines **support vector regression** with prior knowledge of expression profiles from purified leukocyte (type of immune cell) subsets to accurately estimate the immune composition of a tumor biopsy
+++They created this dataset: **CIBERSORT leukocyte reference matrix:** A leukocyte gene signature matrix, which contains 547 genes that distinguish 22 human hematopoietic cell phenotypes, including seven T-cell types, naïve and memory B cells, plasma cells, natural killer (NK) cells, and myeloid subsets.
--> has been validated in different settings

*** Most reference-based methods can **not** identify **new (additional) cell types** in the mixture

==Statistical methods outperform deep learning methods for this task!!!==
some deep learning methods:
- Scaden
- DigitalDLSorter
- DAISM-DNN