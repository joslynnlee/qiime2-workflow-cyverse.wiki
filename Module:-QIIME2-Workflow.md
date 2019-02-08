# Introduction

In this lesson, we will run the Jupyter Notebook `04-QIIME2-workflow`. This lesson assumes you've come comfortable with the Jupyter Notebook and UNIX basics. To run in the `scratch` directory, the Jupyter Notebook will need to be launched differently.

* learn the topics of the QIIME2 workflow
* use the basic UNIX commands to run scripts of the QIIME2 program
* run through the notebook to view various visualization files
-------
1. [Getting Started on QIIME2](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-QIIME2-Workflow/_edit#getting-started-on-qiime2)
2. [Working through the modules](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-QIIME2-Workflow/_edit#continue-in-the-04-qiime2-workflowipynb-jupyter-notebook-that-contains-the-following-four-modules)
3. [Checking on submitted job progress](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-QIIME2-Workflow/_edit#checking-on-submitted-job-progress)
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


### Continue in the `04-QIIME2-workflow.ipynb` Jupyter Notebook that contains the following four modules:

Module: Quality Control - Are my sequences of good quality?

Module: Clustering Sequences - How do I deal with all these sequences?

Module: Phylogeny and Taxonomic analysis - Who do these sequences belong to?

Module: Diversity analysis - How do my samples compare to one another?

### Transferring files after running DADA2
The DADA2 denoising and clustering algorithm takes (~9-12 hours) the longest to run for the QIIME2 analysis. The steps below will walk you through identifying if the output files were generated. If those files are not there, the job may still be running. Which we will use the `top` command to see if the it is.

1. Open a new Web Shell.
![]()
2. Type the command `pwd`. This will tell us our current working directory.
> Note: we don't type the prompt `$`. The prompt `$` is the computer telling us it is ready to accept a command.
```
$ pwd
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/09-pwd.png)

3. Remember we submitted our job in the `scratch/2018` directory. 

<img src="https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/filesystem-setup.jpg" width="500" height="500">

We need to change directories from our home(cyverse user name). To practice moving around our file system. Our current working directory is our cyverse home. Thus we need to move up two into the `root` which `scratch` is under.
```
$ cd ../..
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/10-cd-root.png)

4. Using the `ls` list command, we can view the contents within our `scratch/2018` directory. To print the contents within the `2018` directory inside `scratch` We use the options `-l` for long form, `-t`  to show the newest files/directories first and `-h` human-readable to see the file size. 
```
$ ls -lth scratch/2018
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/11-ls-scratch-2018.png)

We should see the three output files. If you do, go to step 8 to transfer those files to the CyVerse datastore. You can also go ahead and [suspend the instance.](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#suspending-an-instance)
```
stats-dada2.qza
rep-seqs-dada2.qza
table-dada2.qza
```

5. If you don't see those files we can run the command `top`.
```
top
```

6. How to read the top output. Below is an example output of running `top`:
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/12-top.png)

The Main Table contains 5 lines. We won't focus on those now. Below this Main Table is a grey line. The following headers are important to us.

`PID` is the Process ID also known as job number.

`USER` is User - your CyVerse Username

`%CPU` is CPU used by process as a percentage

`%MEM` is Memory used by process as a percentage

`TIME+` is the Time process has been running (300:04:09 is 300 minutes, 5 seconds)

`COMMAND` is the program, software, process running. 

If DADA2 is still running, the top line will print the `USER` YOUR-CYVERSE-USERNAME has `%CPU` at 100% running `COMMAND` R. You are unable to Suspend your instance. 

7. To exit out of `top` type the key `q`. This will take you out of interactive and back to your prompt `$` screen.

8. To transfer files to the Data Store, we will initiative iCommands by typing `iinit`. You will be asked to enter your CyVerse password. **It will not show was your type.**
```
$ iinit
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/13-iinit.png)

9. Next we will make a new directory using the iCommands `imkdir` in our CyVerse Data Store. This will contain our output files we generated. Remember the `i` before `mkdir`.
```
$ imkdir DADA2-output
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/15-imkdir-dada2.png)

10. To see if you generated a the new file on the CyVerse Data Store, run the `ils` iCommand. 
```
$ ils
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/16-ils-dada2.png)

11. Using the `iput` command, we will transfer three files from our `scratch/2018` directory into our CyVerse Data Store `DADA2-output` directory. We introduce the wildcard `*` which says take all files with that have an `.qza` ending. The wildcard acts as a a fill-in-the-blank for any text is allowed but a find must end with a `.qza`.
```
$ iput scratch/2018/*.qza DADA2-output 
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/17-iput-qza.png)

11. To check if files transferred to the CyVerse Data Store, use `ils`.
```
$ ils DADA2-ouput
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-qiime2-workflow/18-ils-qza.png)

12. Exit out of the web shell.
13. Place your instance into `Suspend` mode. [Instructions here.](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#suspending-an-instance)