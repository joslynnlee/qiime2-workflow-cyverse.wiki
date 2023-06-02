## Welcome to the Microbiome CRE wiki!

This is the home page for setting up compute resources on CyVerse to run through a [QIIME2](https://qiime2.org/) workflow on a 16S rRNA amplicon dataset.

The modules can be accessed below or on the side panel. Below describes the lessons:

### Introductory modules

[Module: Introduction to Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook)

This module introduces the background reproducibility and running Jupyter Notebooks. This has been adapted for running on CyVerse's VICE.

[Module: Introduction to UNIX](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-UNIX)

This module runs UNIX exercises in a Jupyter Notebook and common UNIX commands that are useful in general computing but also for integrating in CyVerse.

[Module: Introduction to Cloud Computing](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Cloud-Computing)

This module introduces the set-up for [CyVerse's Atmosphere](http://www.cyverse.org/atmosphere) Cloud Computing. This has been discontinued to the general CyVerse public as of 2022. This is still available as a reference for cloud computing.

VICE and Jupyter Lab is an alternate for Atmosphere: https://cyverse-jupyter-qiime2.readthedocs-hosted.com/en/latest/. Running DADA2 and taxonomy require large amounts of memory and CPU.

[Module: Setting up the System](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Setting-up-your-system)

This module covers moves the user into the `scratch` directory for memory intensive computing processes in Atmosphere. Atmosphere has been discontinued to the general CyVerse public as of 2022. This is still available as a reference for the scratch directories in CyVerse.

### Running a microbiome analysis with the QIIME2 pipeline

[Module: What is a microbiome analysis?](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-What-is-a-microbiome-pipeline-analysis)

This modules introduces a big picture view of the microbiome analysis in QIIME 2.

[Module: QIIME2 Workflow](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-QIIME2-Workflow)

This module contain four submodules but works out in one Jupyter Notebook with the following lessons.

* Module: Quality Control - Are my sequences of good quality?
* Module: Clustering Sequences - How do I deal with all these sequences?
* Module: Phylogeny and Taxonomic analysis - Who do these sequences belong to?
* Module: Diversity analysis - How do my samples compare to one another?