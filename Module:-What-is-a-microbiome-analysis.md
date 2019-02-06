# Introduction

In this lesson, we will learn the bioinformatics overview of how to go from raw sequences to visualizing our sample make-up or how they compare to one another. 

* Learn the conceptual overview of a standard QIIME 2 workflow for analyzing amplicon sequence data
* Understand the input and output files from each step
* Learn about the importance of databases for taxonomy
* Learn about diversity analyses to study samples

-------
Jump to Sections:

1. [Overview on how to conduct a microbiome study](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-What-is-a-microbiome-pipeline-analysis/_edit#overview-on-how-to-conduct-a-microbiome-study)
2. [Using QIIME2 to analyze sequences](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-What-is-a-microbiome-pipeline-analysis/_edit#using-qiime2-to-analyze-sequences)

-------
### Overview on how to conduct a microbiome study

Here we review the entire scope of designing a study to working with the data. The sampling metadata becomes very important for our understanding similarities and differences in our samples.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-conducting-study/conducting-microbiome-study-cropped.jpg)

This image is from the journal "Conducting a Microbiome Study" by Goodrich JK _et al_ (Cell, Volume 158, Issue 2, 2014, Pages 250-262). 

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-What-is-a-microbiome-pipeline-analysis/_edit#introduction)

### Using QIIME2 to analyze sequences

![](https://qiime2.org/assets/img/qiime2.svg)

[QIIME2](https://qiime2.org/)has a wonderful resource of background information for each of the steps. Here is a schematic that covers the major steps we will run in QIIME2 in the Jupyter Notebook.

[Documentation for QIIME2 can be found here.](https://docs.qiime2.org/2018.6/)

![](https://docs.qiime2.org/2018.6/_images/overview.png)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-What-is-a-microbiome-pipeline-analysis/_edit#introduction)

### Demultiplexing
All data that is used as input in QIIME2 is in form of QIIME 2 artifacts, which contain information about the type of data and the source of the data. So, the first thing we need to do is import these sequence data files into a QIIME 2 artifact.

### Denoising and Clustering
Use DADA2 is a pipeline for detecting and correcting (where possible) Illumina amplicon sequence data.

### Taxonomic Classification and Analyses
Explore the taxonomic composition of the samples using taxonomic databases.

### Sequence Alignment and Phylogeny Building
Use several phylogenetic diversity metrics to look at related sequences.

### Diversity Analyses
Computing alpha (measure of community richness) and beta diversity (measure of community dissimilarity), applying related statistical tests, and generating interactive visualizations