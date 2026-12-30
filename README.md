# Bioinformatics-Fundamentals-Project
CS / Mathematics faculty - fall 2026
---

The most important thing:
## Deadlines

  - [x] **Choosing the reference  paper:** 10 Dey
  - [ ] **Sending the results:** 30 Dey
  - [ ] **Sending the video:** 10 Bahman

---

Let's first review the rules:
## Rules
1. The paper must be published in an international conference or journal 2020 or newer
2. The subject must be about an analytical problem in the Bioinformatics Field
3. Data and resources must be accessible for free
4. Watch the computational resource 
5. This paper can be a good staring point for you thesis
6. Watch the time

----

Let's review some analytical problems in the bioinformatics:
## Fields
 -  Genomics
	 - DNA sequence analysis
	 - Variant calling
 -  Transcriptomics
	 - Gene expression 
 -  Proteomics
 -  Structural Bioinformatics
 -  System Biology
 -  Evolutionary genomics
 -  Multi-Omics
	 - Biomarker detection
	 - Missing data imputation
 - Stem-cells fate prediction
 - Identifying cancer stem-cells

---

The journals I want to check for
## Journals
- [ ] Bioinformatics
- [ ] Nature
- [ ] BMC Bioinformatics
- [ ] Briefings in Bioinformatics
## Conferences 
 - [ ] Intelligent Systems in Molecular Biology
 - [ ] European Conference on Molecular Biology

---

OK. I think I've found one.
### FateNet: an integration of dynamical system and deep learning for cell fate prediction

- Github repository link: https://github.com/ThomasMBury/fatenet
- [Dataset](dataset.md) link: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE140802
- Used model: CNN + LSTM

[The article](papers/btae525.pdf)

This paper focus on predicting cell fate specially detecting critical point for a cell.
The central research question is:
**Can we predict when a cell is approaching a fate decision, and determine the type of transition it will undergo, using single-cell RNA-seq data?**

It classify each cell in four classes:
1. **Fold:** fold bifurcation
2. **Pitchfork:** pitchfork bifurcation
3. **Transcritical:** transcritical bifurcation
4. **Null:** no bifurcation

---
## Summary of the paper
### Chapter 1: Introduction
The authors identify a gap between existing single-cell analysis methods and the ability to predict cell fate decisions.
**Tipping point:** A critical threshold associated with a substantial change in a system
As the cell develops, it may reach a point where it commits to one of several possible identities. This is called a **Cell Fate Decision**.
These decisions can be understood mathematically as bifurcations in a high-dimensional dynamical system.

Single-cell RNA sequencing allows us to measure gene expression at the individual-cell level. But we cannot directly observe how each individual cell changes over time.
Two methods for reconstructing the developmental process:
1. **Pseudotime methods** attempt to arrange cells along an inferred developmental trajectory based on their gene expression similarities.
2. **RNA velocity** uses information from unspliced and spliced mRNA to estimate the future direction of gene expression changes.

A dynamical system describes how the state of a system changes over time.
For example, gene expression can be represented as a variable that changes according to a mathematical equation.
As certain parameters change, the system may reach a critical threshold where its behavior changes qualitatively. This is a bifurcation.
We find some signals for discovering that:
1. Variance
2. Lag-1 autocorrelation 
3. Entropy
4. Kolmogorov complexity
They might tell us that a transition is approaching, but not whether the system is going to experience a fold, pitchfork, or transcritical bifurcation.

Two difficulties during modeling and analyzing the gene expression using traditional dynamical system:
1. High dimensionality
2. Lack of temporal correlations
Solution: FateNet

In FateNet we combine:
- Dynamical system theory
- Bifurcation theory
- Deep learning algorithms
- Single cell transcriptomics

---

### Chapter2: Materials and Methods

#### 2.1. Generation of training data
Because we didn't have a sufficiently large biological dataset containing examples of bifurcations, we tried to generate one synthetically.
Each dynamical system consists of the **normal form for a [[Bifurcation]]** and **higher-order polynomial terms with random coefficients** and **additive white noise**.

##### 2.1.1. Different types of bifurcations
1. Fold bifurcation: Two equilibrium states approach each other and eventually disappear when a parameter crosses a critical value
[fold bifurcation formula](images/PastedImage20261221112050.png)

2. Transcritical bifurcation: Two equilibrium branches intersect and exchange their stability.
[transcritical bifurcation formula](images/PastedImage20261221112827.png)

3. The model framework for the Pitchfrod bifurcation is
[pitchfrod bifurcation formula](images/PastedImage20261221113134.png)
