**Q**: Why predicting 3D structure of chromatin may be important?
Non-coding mutations affecting 3D structure (CTCF and TADs) of the chromatin and/or activity of regulatory elements (promoters and enhancers) are likely to change gene expression

TAD loops: 50Kb-1Mb: (average 650Kb in Human genome)
Promoters and enhancers located within the **same TAD** are much more likely to **interact**

3D DNA structure help answer two specific questions:
1. Which genes could be affected by mutations in cis regulatory elements?
2. Which genes could be affected when CTCF sites are disabled by mutations?


Predicting 3D/2D properties of biopolymers (e.g., chromatin) from 1D information (e.g., DNA sequence)

Experimental techniques to profile 3D DNA interactions (or promoter enhancer interactions)
**Chromosome conformation capture** (**3C**) techniques:
- Hi-C maps
- HiChIP
- ChIA-PET

#### CNN: DeepC
**Input**: DNA sequence only
**Output**: prediction of the interaction score for a pair of genomic regions (Hi-C map)
*receptive field (1Mb) - dilution, gated 1-D conv*
Important idea 1:  not raw but skeleton --> 5-kb resolution maps used for training
Important idea 2: Transfer learning (pretrain on chromatin data / ATAC-seq, DNase-seq, CTCF, other TFs, histone marks) after (finetune) use these weights to predict chromatin interactions

What is major drawback?
for different cell-lines, we need to retrain the model on chromatin data
#### CNN + Bi-LSTM + attention layer: DeepTACT
Predicts the interaction between a pair of DNA sequences (given their open chromatin structure); e.g., 2kb enhancer and 1kb promoter --> Does not consider DNA sequence in between the two elements

Bootstrap Sampling -- Data Augmentation -- Training -- Ensemble of bootstrapped models

it actually doesnt work good due to ignorance of the sequence in between two elements
high accuracy in the paper possibly due to controversial procedure to select Negative Set by the authors ofDeepTACT

#### CNN + MaxPool + Transformer Encoder: TransEPI
**Input**: 2.5Mb region that centers on the E-P pair (DNA sequence, CTCF binding sites, chromatin accessibility, 5 histone marks)

#### SOTA: C. Origami