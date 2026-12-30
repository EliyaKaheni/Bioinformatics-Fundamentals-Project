# What is the database about?

**Title:** Lineage tracing on transcriptional landscapes links state to fate during differentiation
**Organism:** Mus musculus
**Public on:** Nov 22, 2019
**Experiment type:** Expression profiling (which genes are on/off and how much do they express) by high throughput sequencing (with NGS device. multiple genes are analysed parallel and fast)

# How did they discover this data?

**Main problem:** It is difficult to understand exactly which adult cells the molecular differences in progenitor cells lead to.

**Method:** 
	1. They give a unique barcode to a any cell
	2. when the cell devide, The daughter cells inherited the same barcode.
	3. In different times they took samples and analyse two things:
		1. Cell's barcode
		2. It's gene expression

**As result they discovered:** 
	1. From which cell does a cell come from
	2. Cell's gene expression change and cell fate during time

# Which files did I download?
1. `normed_counts:` how much did a gene expressed 
2. `gene_names:` list of the gene names
3. `metadata`: each row represents which cell
