# Introduction

In this lesson, we will learn about reproducibility in Jupyter Notebooks

* familiarize yourself with Jupyter Notebooks
* execute cells in a Jupyter Notebook

-------
Jump to Sections:

1. [Welcome to the Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#welcome-to-the-jupyter-notebook)

-------
### Welcome to the Jupyter Notebook

### Introduction

The Jupyter Notebook is an **interactive** computing environment that enables users to author notebook documents that include: 
- code  
- plots *(results)* 
- narrative text *(like above)*
- images *(example diagrams)*
- video

The notebook moves from the terminal (console-base) to providing a web-based interface to capture the computational process of:
- documenting
- executing code 
- communicating the results

Learn more at [Project Jupyter](http://jupyter.org/).

### Why use a notebook like this?

These Jupyter Notebooks provide a complete and self-contained **record of a computation** *(just like a wet-lab notebook)*. These notebooks support reproducible research by organizing and documenting the steps of a bioinformatics workflow. The notebooks let you work with code and see results. The notebooks can also be a teaching guide for running through an analysis.

When you're first learning to run an analysis, you may forget why you chose a particular parameter or where a piece of code came from. These explanatory texts are helpful to one's future self when returning back to the analysis a few months downstream.

Learn more about [reproducibility in Jupyter Notebooks](https://arxiv.org/abs/1810.08055).

The Jupyter Notebook is an interactive environment for writing and running code. Code can be UNIX or python depending on which kernel is running. This can be identified in the top right corner. Bash or python is the language accessible for the notebook running. These notebooks are very different than using the web shell/console. Below assumes you have the Jupyter Notebook running from the web address. The section highlights the important items within the notebook to practice and learn.

Download a copy here:

https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/jupyter-notebooks/Welcome-to-the-Jupyter-Notebook.ipynb

1. Notebooks are files ending with `.ipynb` and can be opened in CyVerse VICE. The goal of these next modules are to work through each of these notebooks! We will start with the `01-Welcome-to-the-Jupyter-Notebook.ipynb`. Click on the title of the notebook to open it up.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/40-filesin-JN.png)

2. You are viewing the top of the notebook. The notebook is an interactive and working document. You can scroll up and down to get an idea the layout of the notebook. 

3. The first thing to do is to make a `copy` of the notebook. Go to `File` --> `Make A Copy`. This will open up a new notebook with `-copy` at the end of the title.

> Note: This allows the original version to be available later if copy notebook become unuseable. You can edit the name of the copy if you wish, be aware which is the original copy.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/03-make-a-copy.png)

4. The first block is called a cell. The cell can be two formats for us: `code` and `Markdown`. We are asked to edit the first cell to fill out information. This cell is a `Markdown` cell. To enter edit mode, highlight the cell by clicking in the area and then pressing `ENTER|RETURN` or using the mouse to doubl-click on a cell’s editor area. This will change the cell to edit mode. When a cell is in edit mode, is indicated by a green cell border. You can type into the cell, like a normal text editor.

In the top cell, delete the text `enter your name(s) here` and add your real name and partner's name (if you have one). Update the other sections. To change out of edit mode, with the cell selected, hold down `SHIFT` and press `ENTER|RETURN`. 

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/04-editing-cell.png)

5. Under the section `What are these cells` we first encounter how to work with a `code` cell. We know it is a code cell because it has square brackets `[]` next to the cell. We can look at the pull-down menu to see `code`.

[More about `code` cells](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Running%20Code.html#)

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/07-code-cell.png)

6. The second type of cell is `Markdown`. Markdown is a popular markup language that is a superset of HTML. The Markdown language allows us to edit in real time and save notes for later.

[More about `Markdown` cells](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html)

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/08-markdown-cell.png)

7. To save a hard copy of the Jupyter Notebook as an `.ipynb` format. This will directly download on to your local computer which is recommended when you final copy is filled in. To do this, go to `File` --> `Download as` --> `Notebook (.ipynb)`. This will be a format to only open in a Jupyter Notebook reader and it can be shared with others.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/05-download-as-ipynb.png)

8. The Jupyter Notebook may not always automatically save. It is always essential to regularly `Save and Checkpoint`. To do this, go to `File` --> `Save and Checkpoint`. The notebook can also be saved and transfer to the CyVerse Data Store. The instructions are found at the end of the Jupyter Notebook.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/06-save-and-checkpoint.png)

[More information on Jupyter Notebooks](http://nbviewer.jupyter.org/github/ipython/ipython/blob/3.x/examples/Notebook/Index.ipynb)

[More information on Markdown](https://help.github.com/articles/getting-started-with-writing-and-formatting-on-github/)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)