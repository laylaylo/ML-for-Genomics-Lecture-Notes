1. **Single nucleotide polymorphism (SNP)** _vs_ rare variant (a.k.a. mutation)
	- SNPs are DNA variants frequent in the population: >1%
	- Most SNPs have no effect on health or development
		- Roughly 0.1% of the genome (~ 3-5M common SNPs)
		- 50-200 new mutations per generation
		- 10-20K germline mutations per individual
	- SNP data come from DNA sequencing or SNP microarray experiments: 3-10 million positions 
	- SNP: common variant (~3M in one individual), shared
	- rare variant (~10K in one individual), private
2. Germline vs Somatic variants
	- Germline variants: present in egg or sperm, are **heritable** (present in all cells of the body)
	- Somatic variants: occur in non-germline tissues, are **nonheritable** (present in certain cells (e.g. cancer cells))
3. Coding vs Non-coding variants
	- Coding variant (<5% of variants): present in coding exons; may cause different protein folding and/or quick degradation
		- missense mutation (change of one amino acid; can be benign or deleterious)
		- nonsense mutation (creates STOP codon; deleterious)
		- "silent" mutation (no change if amino acid; usually benign, no strong consequences)
		- frameshift mutation (usually introduces premature STOP codons and lots of amino acid changes; very deleterious)
	- Non-coding variant (>95% of variants): occur within and outside of genes, but not in coding regions; may influence (or not, in most cases) gene expression, promoter usage and mRNA transcript stability (usually negatively)
		- splice donor and acceptor sites
		- miRNA binding sites
		- Promoters and enhancers
		- CTCF binding sites (insulator elements)

Understanding the impact of coding mutations is more or less a solved task
ML methods still needed for non-coding mutations!! (~98.5% of the genome is non-coding)

Two experimental protocols providing information about (possibly) functional non-coding variants can be used to validate ML methods:
	- ==GWAS==: Genome-wise association study: https://www.ebi.ac.uk/gwas/
		Tests the linkage between SNPs and Disease/Phenotype
	- ==eQTLs==: expression quantitative trait loci: https://www.gtexportal.org/home/
		Tests the linkage between SNPs and gene expression
	 *GWAS hits are often eQTLs for some tissue*

What? 
- [[Prediction of transcription factor binding sites]]
Why?
- Understand outcome of SNPs and mutations (contribute to “Decoding the human genome”)
How?
- Historical statistical models: e.g., Position Weight Matrices (PWM)
- Convolutional neural networks
- Recurrent neural networks (LSTM and GRU)
- Attention mechanisms
- Additional data input: profiles of open/accessible chromatin

What? 
 - [[Prediction of accessibility of the chromatin from DNA sequence]]
Why?
- Understand outcomes of genetic variants
How?
- CNN and previously discussed deep learning approaches
- Hidden Markov Models (HMM)
- Latent Dirichlet Allocation (LDA)

Underlying biological intuition:
• Genomic variants may affect TF binding
• Changes in TF binding may affect the presence of histone post-translational modifications (histone marks)
• Changes in histone marks may cause changes in gene expression (Project 1)

**Histone marks** are chemical posttranslational modifications of histones that indicate cell machinery which genes to transcribe and/or where to start the transcription. They are associated with active gene transcription and gene repression.

Chromatine states predict [[Gene Expression]] better than transcription factor binding sites!

What?
• [[Annotate a genome for a  given cell type]]
Why?
• Understand the function of the genome and possible effect of mutations (contribute to “Decoding the human genome”)
How?
• Hidden Markov Models (HMM)
• Latent Dirichlet Allocation (LDA)

**biopolymers** : DNA and proteins

What?
• [[Prediction of 3D structure of the chromatin]] (importantly, promoter-enhancer interactions, CTCF loops)
Why?
• Understand outcome of non-coding mutations (contribute to “Decoding the human genome”)
How?
• CNN
• LSTM
• self-attention (Transformers)

What?
• [[Prediction of 3D structure of proteins]] 
Why?
• Better predict function of proteins
• To see other examples of ML methods for prediction of biopolymer self-interactions
How?
• CNN
• self-attention (Transformers)
• Multiple species alignment (MSA)

What?
• [[bulk RNA-seq analysis]]
Why?
• Understand the tissue composition of tissues (e.g., tumor tissue), [[Gene Expression]]
How?
• Independent component analysis (ICA)
• Non-negative matrix factorization (NMF)
• Reference-based methods

What?
• Get aquatinted with single cell transcriptomics data ([[scRNA-seq]])
• Learn how to impute 0 counts (‘dropout’ effect)
Why?
• Analysis of scRNA-seq data is a great playground for ML methods
• Analysis of scRNA-seq helps address dozens biological questions linked to the heterogeneity of normal and tumor tissues
How?
• Autoencoder-based methods
• Markov affinity-based graph imputation (MAGIC)

What?
• [[Spatial Omics]]
Why?
• Spatial data contains information not available in scRNA-seq
• We want to be able to reason about tissue structure and function on a higher level
How?
• Graph Neural Networks
• Optimal Transport

What?
• [[Multi-omics Integration]]
• Extract complete information about cell states and tissue composition from heterogeneous sources (transcriptomics, DNA, chromatin, imaging, etc.)
Why?
• Better understand the biology of cell types/tissues
• Take advantage of the diverse experimental technologies
How?
• Integrate different data modalities at different stages of the analysis 
	• with statistical methods (canonical correlation analysis, mutual nearest neighbors)
	• using deep learning (autoencoder-based)

What?
• [[Survival Analysis]]
• Learn how to build models to work with censored data, e.g., predict survival of cancer patients
Why?
• Guide treatment decisions
• Interesting extension of standard regression models
How?
• Cox Proportional Hazards model
• Cox loss function


What else can be predicted from DNA?
- Predict nucleosome positioning
- Predict TSS and promoters
- Predict histone marks
- Predict locations and structure of protein encoding genes from unannotated DNA
- Predict locations of gene splice sites
- Predict microRNA binding to mRNA
- Predict protein-RNA binding (accounting for RNA secondary structure)
- Predict DNA replication origins

==CpG Islands== CpG islands mark important regulatory regions: Gene promoters
**CpG islands** are regions of DNA where **CG dinucleotides** (a cytosine followed by a guanine) occur at much higher frequency than expected by chance.
**Normal genome**: CG dinucleotides are relatively rare (~1% of dinucleotides) because: CG → TG mutations are common

**CpG islands**: Regions (typically 500-2000 bp) where:
- CG frequency is close to the expected 4-6% (closer to random chance)
- They remain **unmethylated**, protecting them from the CG → TG conversion
- Found at ~60-70% of human gene promoters