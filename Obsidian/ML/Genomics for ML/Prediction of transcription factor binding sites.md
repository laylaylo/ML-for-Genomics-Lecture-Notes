Models
- Historical statistical models
	- Enumeration
	- UIPAC consensus
	- Position Weight Matrices (PWM)
- Convolutional neural networks
Experimental techniques to obtain data to train the models
- Protein-binding microarray (PBM) - in vitro
- Systematic evolution of ligands by exponential enrichment (SELEX) - in vitro
- Chromatin immunoprecipitation and sequencing (ChIP-seq) - in vivo
- ChIP-exo - in vivo
Example of a published method
- DeepBind (CNN & LSTM)
- DanQ (combination of CNN & bi-LSTM)
- DeepD2V


Enumeration: list
- binding affinity is not binary - strong vs weak binding
- some binding sites can be missed in the experiment
IUPAC: as a summary list: list + align --> code/consensus
- binding affinity is not binary
- give no weights /  probabilities
Position Weight Matrix (PWM), a.k.a Position-specific scoring matrix (PSSM)
- higher the score, stronger the binding
- Poisiton frequency --> Position probability --> Position weight
- PWM scanner is essentially Naive Bayes classifier 
- Visualization: ==Sequence logo== proportional to position probabilities
- manually created datesets: HOCOMOCO 
- positional dependencies between nucleotides are not taken well into account
- need more than 1 PWM for TFs that have different spacers between two-block binding motifs

[[CNNs]]
Input: **Nucleotide sequence**
Output: **Score modeling binding affinity** (regression) or **binding status** {0,1} (classification)
+Parameter sharing contributes to the translation invariance of CNN architecture
+beauty of dilation: you can increase the receptive field
+border handling: (1) padding with zero = same padding, (2) valid padding, output will be smaller than input
+Pooling layer (after convolution and after activation), examples: max-pooling, avg-pooling, random-pooling, combinations. Pooling (with stride >1) is a form of non-linear down-sampling Intuition behind it: “The exact location of a feature is less important than its rough location relative to other features”

height and width decrease but depth increases so we capture more and more feature in each step

Typical regularization methods:
- drop out
- drop connect
- stochastic pooling
- early stopping

CNN applied to DNA: 1D with 4 channels (ATGC like RGB channels)

Why do we need to use several filters?
- to capture binding sites corr' different conformations of the same TF
- to capture binding sites corr' to both direct and undirect binding a TF
- to capture binding of TF complexes

Why else can CNNs be good for TF prediction?
We can train this models in a multi-tasking way. We have the same input but we predict several outputs. For example, experiments for different cell types. Or even we can build models that predict binding sites of many TFs at once, and maybe there'll be some sharing of some grammar.

**How to improve prediction accuracy?**
- use different neural architecture
	- use different encoding: k-mer embedding instead of one-hot encoding, word2vec
	- optimize CNN structure
		- multi-layer CNN
		- diluted CNN
		- random init vs known-PWM-based init
	- use RNN such as LSTMs
	- use attention mechanisms
- biological idea: multi-task (eg train on different TFs and different cell lines simultaneously)
- use some prior biological knowledge
	- [[Open Chromatin]] (profiled with DNase-seq)
	- other chromatin marks ($)
	- evolutional conservation (if you know how...)

#### DNase accessibility information enhances these models:
CENTIPEDE method:
**Input**:  PWM scores, sequence conservation, DNAse-seq and, optionally, histone marks
**Model**: Bayesian mixture model

Arvey's method:
**Input**:  _k_-mers allowing for _m_ mismatches in a dinucleotide alphabet (k = 8; m = 2) + DNAse-seq
**Model**: SVM classifier

FactorNet:
**Input**: one-hot encoding of DNA sequence + DNAse-seq + 35 bp mapability uniqueness
**Model**: hybrid convolutional and recurrent architecture (~DanQ + open chromatin)

DeepGRN
**Input**: one-hot encoding of DNA sequence + DNAse-seq + 35 bp mapability uniqueness
**Model**: hybrid convolutional and recurrent architecture + ensembling with attention modules
Single attention module (soft attention): importance of different regions
Pairwise attention module: importance between each pair of positions

Transformer building blocl: a scaled dot-product attention unit
Self-attention can be applied on CNN output in the context of DNA analysis

==DNA mappability ==
- **1.0 (high mappability):** This sequence is **unique** in the genome - reads from here can be confidently assigned to this location
- **0.0 (low mappability):** This sequence appears in **multiple locations** - you can't tell where a read actually came from
Why this matters?
When you sequence DNA (ChIP-seq, ATAC-seq, DNase-seq, etc.): You get short reads (50-150 bp) and need to align them back to the reference genome.

==***k-mer encoding***==
AGCCT = {AGC, GCC, CCT} (k=3, stride size=1)
AGCCT = {AGC, CCT} (k=3, stride size=2)
K-mers can be transformed into numbers with **word2vec** with a continous bag-of-word model

==in vitro==: on cells that are extracted from the body and cultured in dish?
==in vivo==: in the tissue, the organ could dead or alive
==in silico==: simulated data

 Protein-binding microarray (PBM) 
 problems: DNA is accessible, there is only one TF so complex molecules in genoms are not taken into account. No Genomic context at all, but clean technique. Cannot accomodate all possible oligomers beyond 10bp.

[[RNNs]] 
Many-to-one & Many-to many RNN: both can be useful for DNA analyses
![[Many-to-one_Many-to-many_RNN.png]]![]()
Many-to-many between layers for multi-layer RNN/LSTM/GRU

Advantage of RNN over CNN:
- learns sequential info ("I had washed my car" != "I had my car washed")
Problem of RNN:
- known for exploding and/or vanishing gradients
- Solution against short-term memory (vanishing gradients): gated units of LSTM and GRU networks
In the context of DNA analysis bidirectional LSTM (==bi-LSTM==) are widely used
![[biLSTM.png]]
Drawbacks of LSTM/GRU:
- difficult to interpret to understand what they've learnt
- long range dependencies are still difficult to capture
- number of weights ~4n(d+n), where n is num of hidden units and d is dim of input x -- very large models, lots of computational resources

**hybrid** convolutional and LSTM framework, example: DanQ
Convolution layer captures regulatory motifs, while the LSTM layer captures long-term dependencies between the motifs in order to learn a regulatory ‘grammar’ to improve predictions
+Reverse complements were included, effectively doubling the size of each dataset
For evaluating performance on the test set, the predicted probability for each sequence was computed as the average of the probability predictions for the forward and revers complement sequence pairs
to avoid **data leakage**: Samples were stratified by **chromosomes** into strictly non-overlapping training, validation and testing sets
because sequences on the same chromosome are often **highly similar** due to:
- shared evolutionary history
- local sequence patterns
- nearby regulatory elements

**hybrid** convolutional and LSTM framework with **Word2vec** DNA encoding, example: DeepD2V
better than DeepBind, DanQ 
DeepD2V RNN < BiLSTM < CNN < CNN + BiLST on all ROC-AUC, PR-AUC, F1 
(for same model ROC > PR > F1 prob due to nature of the metric)

Why may we need **[[Attention]]**?
Attention is the ability to actively process specific information in the environment while tuning out other details.
*Self-attention*, sometimes called *intra-attention* is an attention mechanism relating different positions of an input sequence in order to compute a representation of the sequence.
RNNs have troubles to learn what to memorize about the past and what to forget using the backpropagation algorithm; Attention mechanisms allow to use the input as a whole and use all information about all input variables without forgetting

TBiNet: combination of CNN + Attention mechanism + biLSTM and multitasking for several TFs (FC layer)
By adopting the attention mechanism, TBiNet could focus more on DNA sequence region containing TF binding motifs and thus improve its performance. Its attention is not really "self-attention" as it uses a **fixed query vector** that is randomly initialized and learned during training to learn important motifs and get those positions / soft attention.

==SELEX==
Based on 14bp randomized regions.
amplify DNA technique: PCR amplification
again no nucleosomes, no other factors at all

==ChIP-seq==
Genome-wide in vivo profiling of TF binding sites!
work in context of cell nucleus
cross-link proteins to DNA, glued to DNA, so they cannot unbind from DNA
cut DNA into small pieces
get rid of DNA which was not bound to our proteins
add bead-attached antibodies to immunoprecipitate target protein
.bw or .bigwig format
+you can also do this experiment for histones
extract 2 types of info:
- peak top: approx. binding position of a TF
- peak height: approx. freq. of binding or binding stability

similar techniques: CUT&RUN, CUT&Tag, ChIP-Nexus

ChIP-exo
much finer resolution of binding, better visualize difference types of motif
experiment technique is almost the same as ChIP-seq, on top of it exonuclease digestion, so DNA fragment is smaller (just the part protected by protein) and this will give us the exact location of TF on DNA
then align using multiple sequence alignment

in vitro --> easy to analyze
in vivo --> captures complex combination of motif architecture

In the end of Lec overviews DeepBind paper (24Sept)