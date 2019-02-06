# Introduction

In this lesson, we will run the Jupyter Notebook `04-QIIME2-workflow`. This lesson assumes you've come comfortable with the Jupyter Notebook and UNIX basics. To run in the `scratch` directory, the Jupyter Notebook will need to be launched differently.

* learn the topics of the QIIME2 workflow
* use the basic UNIX commands to run scripts of the QIIME2 program
* run through the notebook to view various visualization files

-------
### Getting Started on QIIME2

In the previous Modules, we launched the Jupyter Notebook in our `home` account. We will be re-launching the Jupyter Notebook in our `root` directory. Your instance may be suspended, be sure to relaunch your instance to active. ([See section: Resuming an Instance](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#restarting-up-instance))

1. Open up the `Project` with your launched instance. Click open a new `Open Web Shell`:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/44-launchnewwebshell.png)

2. Check your current working directory. You may be in your `home` directory. Remember we type to command after the command prompt `$` in our terminal:

```
$ pwd
```

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/01-start-to-scratch.png)

3. If in the home directory, we will need to move up to the `/` `root` directory. In the schematic below, we see that it is two levels up.

<img src="https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/filesystem-setup.jpg" width="500" height="500">

4. Use the change directory `cd` command and `..` to move up two directories into `root`.

```
$  cd ../..
```

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/02-change-to-root.png)

5. Here we can list our current directory or look before the command prompt to see our location in `/`:

```
$ pwd
```

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/03-check-where-you-are.png)

6. Now let's see if the `/scratch` directory is in our current location:

```
$ ls
```

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/04-view-contents.png)

7. Since we are in the correct location and will be able to access the `/scratch` directory along with our `home` directory. Let's launch the Jupyter Notebook here, it will allow us to toggle between directories. Use the `ezj` command:

```
$ ezj
```

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/05-launch-JN.png)

8. Previously launching a Jupyter Notebook, we needed to copy the web address. Double click on the screen and drag.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/06-copy-paste.png)

9. Open up a new tab in the web browser. Paste in the web address:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/07-browser-copy.png)

10. The opening screen we want to see is below. We can click on the `scratch` directory to begin working with our data!

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/08-JN-home.png)

11. Continue in the `04-QIIME2-workflow.ipynb` Jupyter Notebook that contains the following four modules:

Module: Quality Control - Are my sequences of good quality?

Module: Clustering Sequences - How do I deal with all these sequences?

Module: Phylogeny and Taxonomic analysis - Who do these sequences belong to?

Module: Diversity analysis - How do my samples compare to one another?