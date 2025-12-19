Open chromatin profiles provide additional information about ‘functional’ parts of the genome (in a ==cell type-specific== manner)
Chromatin states predict gene expression better than transcription factor binding sites.

Creation of a _de novo_ binding site of a TF that can open chromatin.
Disruption of CpG Islands can close chromatin.

**Supervised models answer**:
- _How_ does sequence determine function?
- _What will happen_ if I mutate this base?
- Which TF motifs are functionally important?

**Unsupervised models answer**:
- _What type_ of regulatory element is this?
- _Where_ in the genome should we focus?
- What's the epigenetic state in this specific cell type?

Supervised and unsupervised models are complimentary!!
#### Basset (2016)
Train on DNase-seq, 
On ENCODE (Encyclopedia of DNA Elements) data which contains:
- Chromatin accessibility: DNase-seq, ATAC-seq
- TF binding: CHIP-seq
- Histone modifactions
- Gene expression: RNA-seq

Optimized the architecture hyperparameters with Bayesian optimization, implemented in the package Spearmint

outperforms gkm-SVM: gapped k-mer SVMs
 Discoveries:
 - Genomic causes of vitiligo

#### DeepSEA (2015)
Train on DNase-seq, ChIP-seq histone data
DeepSEA learns regulatory DNA code predicting large-scale chromatin-profiling data, including
- TF binding
- DNase I sensitivity
- histone-mark profiles

What may be missing in the DeepSEA approach?
- Predictions are not cell type-specific
	- Can be solved by manual tuning at the final step of logistic regression by choosing epigenetic profiles and TFs from a give tissue and tissue-associated variants

- Information about gene expression is not used during the training
	- (Not every change in open chromatin, activation of enhancer and promoters)

2018: CNN-based ExPecto and Basenji methods use gene expression for training
2020: Basenji 2 improves predictions ==by multi-task training on human and mice genomes== cool idea
2021: Transformer-based Enformer method integrates information from distant enhancers (up to 100 kb away)
2022: Using graph attention networks to exploit the connectivity of distal elements up to 2 Mb away in the genome, GraphReg models gene regulation from DNA or/and chromatin features
2025: Borzoi (after lecture paper)