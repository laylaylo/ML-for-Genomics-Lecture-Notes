Chromatin states predict gene expression. Given significant correlations between histone modifications, we assume there is some latent representation of these data (biologists refer to it as a chromatin state)

**Decoding chromatin states**

Can we learn these association rules and decode chromatin states in an **unsupervised** way?

ChromHMM (2012)
based on Hidden Markov Models

Hidden Markov Models (1966!)
Since then HMMs were used for
- DNA alignment (1986)
- Gene prediction (1993)
- Modeling linkage disequilibrium and detecting recombination hotspots (2003)
- RNA secondary structure (2004)

annotate the genome for “hidden” features: exon-intron structure, splice sites, chromatin states

In Hidden Markov Models, we try to learn the sequence of the hidden states based on the values of the observed (emitted) variables.
- the num of possible states is fixed
- emission probabilities can be learned
- set of values for Y is fixed

            One Path                    All paths
Scoring      
Decoding  Viterbi decoding (most likely path)  -  Posterior decoding  (path containing most likely state at any time point)   
Learning   Supervised & Unsupervised                  Unsupervised (Baum-Welsh training)

Latent Dirichlet Allocation (LDA)
**Topic modeling**: an alternative to the HMM for cell type-specific functional annotation of genomic variants

Key idea of **topic models**: Each observation (a document) is modeled as a convex mixture of _k_ topics (_k_ is set but topics are learnt); topics determine which words (distributions) are used in each document

**Latent Dirichlet Allocation** (**LDA**) is one of the most used topic modeling techniques

**Topic modeling**: application to variant effect prediction
**FUN-LDA** method

!!! Application of HMM/LDA method to chromatin information only does not allow us to predict creation of _de novo_ regulatory elements (e.g., activation of a promoter or creation of an enhancer or insulator element)