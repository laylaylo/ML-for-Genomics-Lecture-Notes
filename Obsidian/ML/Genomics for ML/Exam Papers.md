
## Flashzoi
first 3-4 lecture of the course

**Borzoi**, **Enformer**, **Borzoi**, **Flashzoi**
They all predict genomic readouts (like RNA-seq gene expression, chromatin accessibility, and transcription factor binding) directly from DNA sequences.

*Enformer*
**Key Innovation:** It considers a long sequence context of up to 500 kb pairs to integrate long-range interactions between regulatory elements.
**Architecture:** It uses convolutional layers to capture local motifs, followed by transformer layers to handle long-range dependencies.
Predicts at **128 bp** resolution

*Borzoi*
**Architecture:** It uses a U-net architecture. It processes 524 kb of DNA using a "convolutional tower" to create embeddings, passes them through eight transformer blocks, and then upsamples them back to a higher resolution (32-base pair).
Predicts at **32 bp** resolution
Like Enformer, it processes the sequence down to a 128 bp bottleneck for its Transformer layers, but it then **upsamples**that information back to a 32 bp resolution using skip connections.
dataset: ENCODE & GTEx
Because Borzoi models RNA-seq tracks directly, it is much better at predicting the effects of **eQTLs** (expression Quantitative Trait Loci).

*Flashzoi*

**Q:** Why is predicting RNA-seq from DNA sequence especially challenging compared to other modalities, and how does Borzoi address this challenge? What is the added information we get from predicting RNA-seq coverage rather than something like CAGE?
**A**: Predicting RNA-seq coverage directly from DNA sequence is more difficult than predicting other genomic assays like *ChIP–seq, DNase–seq, or ATAC–seq* because RNA-seq reflects a much broader and more complex regulatory landscape. While other assays capture local activity within a few hundred base pairs, RNA-seq reads originate from transcripts that may span hundreds of thousands of nucleotides. Therefore, RNA-seq coverage pattern depends on distant cis-regulatory elements as well as on multiple layers of regulation including transcription initiation, splicing, termination, polyadenylation, and RNA stability. Modeling these combined processes from sequence alone is computationally demanding and conceptually complex.  
  
Borzoi addresses this challenge by combining a large input context with manageable resolution. Specifically, it processes 524-kilobase sequence windows and predicts RNA-seq coverage in 32-base-pair bins, allowing the model to capture long-range regulatory interactions while maintaining sufficient resolution to learn exon–intron structure and splicing patterns.

Compared to predicting cap analysis of gene expression (*CAGE*) signals, which only capture transcription initiation at the 5′ end of transcripts, modeling full RNA-seq coverage provides richer information of gene regulation. It captures expression across exons and isoforms, so reflecting not only transcriptional but also post-transcriptional regulation. In other words, Borzoi can learn to capture events such as alternative splicing and polyadenylation that are not captued in CAGE-based approaches.

## CellUntangler
scRNA-seq lectures
## Thunder
deconvolution of Hi-C data


*** Don't ignore supplementary methods
*** Check any relevant info on the topic online (eg similar methods cited in the paper)
*** Understand all metrics used in evaluating the method

Questions to be asked: 
• General questions: e.g., “What is the main problem solved by the proposed method?”
• Technical questions specific to this paper
• Questions relating the paper content to the lecture content
## Not Covered in First 3 Papers
Survival Analysis
Spatial omics

• Questions requiring further web search