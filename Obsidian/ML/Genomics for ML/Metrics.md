### PR AUC (Precision-Recall Area Under Curve)

**PR AUC** measures how well a model distinguishes between positive and negative examples, specifically useful for **imbalanced datasets**.
Transcription factor binding sites are **rare** - most genomic positions are NOT binding sites. In such imbalanced cases, PR AUC is more informative than regular ROC AUC because it focuses on how well you find the rare positive class.
---> Focuses only on positive class performance

**Precision:** Of all the sites the model predicted as binding sites, what fraction are actually binding sites?  (TP / (TP + FP))
**Recall:** Of all the true binding sites, what fraction did the model find? (TP / (TP + FN))

**Range:** 0 to 1 (higher is better)

### ROC AUC (Receiver Operating Characteristic Area Under Curve)
Plots **True Positive Rate (Recall)** vs **False Positive Rate**
**True Positive Rate (TPR):** TP / (TP + FN) - same as Recall
**False Positive Rate (FPR):** FP / (FP + TN) - fraction of negatives wrongly classified as positive
**Range:** 0.5 (random) to 1.0 (perfect)
**Limitation:** Can be misleadingly high for imbalanced datasets because it considers true negatives (which dominate in imbalanced data)

### F1
**F1** is the harmonic mean of precision and recall, calculated at a **single classification threshold**.
**Formula:** F1 = 2 × (Precision × Recall) / (Precision + Recall)
**Range:** 0 to 1 (higher is better)
Useful when false positives and false negatives are equally costly

### ARI (Adjusted Rank Index)
Measures **clustering quality** by comparing predicted clusters to ground truth labels. 
**Range:** -1 to 1 (0 = random, 1 = perfect agreement) 
**Adjustment:** Corrects for chance agreement, so random clustering scores ~0 (not 0.5) Common in single-cell analysis to evaluate how well cell type assignments match known labels

### NMI (Normalized Mutual Information)
Measures **information shared** between predicted and true clusters. 
**Range:** 0 to 1 (higher is better) **Advantage:** Less sensitive to cluster size imbalance than ARI 
Quantifies how much knowing one clustering tells you about the other

### medianSil (Median Silhouette Score)
Measures how **well-separated** clusters are, without needing ground truth labels. **Calculation:** For each point, compare distance to own cluster vs. nearest other cluster 
**Range:** -1 to 1 (higher is better, >0.5 is good separation) 
Useful for **unsupervised** clustering evaluation - tells you if clusters are compact and distinct
### AvgBIO (Average Biological Conservation)
Measures if **biologically similar cells cluster together** (e.g., same cell type). 
**Range:** 0 to 1 (higher is better) 
Complements batch correction metrics - you want high AvgBIO (biology preserved) and low batch mixing
### p-Value
Measures **statistical significance** - probability of observing results if null hypothesis is true. **Interpretation:** p < 0.05 typically considered significant 
**Caution:** Small p-values don't mean large effects; sensitive to sample size
### z-Value
Measures **how many standard deviations** a value is from the mean. **Formula:** z = (x - μ) / σ Used for standardization and identifying outliers (|z| > 2 or 3 is unusual)
### Concordance index (c-index)
Measures **ranking quality** for survival/time-to-event models. 
**Interpretation:** Probability that model correctly orders pairs of samples by survival time **Range:** 0.5 (random) to 1.0 (perfect) Equivalent to ROC AUC but for censored survival data
### AIC

### Integrated Brier Score (IBS)
alternative c-index

### Pearson's R

### Spearman's Correlation

### Simpson's Index
Measures **diversity** - probability that two randomly selected items belong to different categories. **Range:** 0 to 1 (higher = more diverse) In genomics: used for clonal diversity, microbial community diversity, or cell type heterogeneity

# Preprocessing

### Library Size Normalization
single cell: **CPM/CPK**
bulk: **FPKM/RPKM**

### Log Normalization
**Why:** Gene expression follows a zero-inflated distribution with high variance.
**Method:** Applying a `log1p` (log(x+1)) transformation stabilizes variance and makes the data more normal-distributed for downstream ML algorithms

### Feature Selection
**Curse of Dimensionality:** scRNA-seq has ~20,000 genes. Most algorithms struggle with this width.
**Method:** Selecting the top ~3,000 **Highly Variable Genes (HVGs)** is standard practice to focus on biologically relevant variance.

### Imputation
**Problem:** Single-cell data is "zero-inflated" (transcripts are missed due to low capture efficiency).
**Methods:**

        ▪ **kNN-smoothing:** Approximating values from neighbors.

        ▪ **MAGIC:** Uses diffusion geometry/random walks to fill in gaps.

        ▪ **Autoencoders:** Models like scVI use Zero-Inflated Negative Binomial (ZINB) loss functions to learn the underlying distribution and impute values.

### Batch Correction
    ◦ **Regression-based:** Using linear models (e.g., limma, ComBat-seq) to regress out technical factors.

    ◦ **Manifold/Graph-based:** Methods like **Harmony** (Maximum Diversity Clustering) or Seurat (CCA) align datasets in a lower-dimensional space.

Common Metrics in the Field