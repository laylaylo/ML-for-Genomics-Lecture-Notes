Proteins are sructured in 4 different layers:
- Primary structure (input to the models)
- Secondary structure: alpha-helix, beta-sheets
- Tertiary (3D structure)
- Quaternary

Large dataset: Protein Data Bank contains close to 215000 experimentally validated amino acid sequence and 3D structured.

==Open challenge==: We don't really have the experimental validation to check whether these models can work on **modified proteins** (mutated proteins) or artificial sequence of amino acids.

Steps for prediction of protein 3D folding:
![[ProteinFolding.png]]

#### SOTA: AlphaFold 2
**Input**: Protein sequence
**Output**: 3D structure

#### CNN-based ResNet RaptorX
**Input**: Protein sequence
**Output**: Contact map

uses ***Multiple species alignments (MSA)*** to get information about most important residues and their interactions (eg via co-mutations)

Predict 3D protein folding from contact map by using **CNS suite** tool