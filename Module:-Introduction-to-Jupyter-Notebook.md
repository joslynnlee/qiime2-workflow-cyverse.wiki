# Introduction

In this lesson, we will learn how to use Jupyter Notebooks on our CyVerse Atmosphere Instance.

* reconnect to an suspended instance
* learn transfer data from CyVerse Data Store to the instance
* familiarize yourself with Jupyter Notebooks

-------
Jump to Sections:

1. [Restarting an Instance](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#restarting-up-instance)
2. [Transfer files from shared directory](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#transfer-files-from-shared-directory)
3. [Welcome to the Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#welcome-to-the-jupyter-notebook)

-------
### Restarting up Instance

To conserve allocation units (AUs), an instance can be suspended. The instance will need to be `resumed`.
Resuming a suspended instance

1. Click Projects on the menu bar and then click to open the project, here `qiime analysis`, with the instance to resume.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/60-projects.png)

2. Click the checkbox for the suspended instance to resume.

3. Click Resume at the top right.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/62-click-resume-instance.png)

4. After reading the message, click Yes, resume this instance. 

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/63-click-yes-instance.png)

5. The instance status changes to Suspended - resuming.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/64-instance-resuming.png)

6. The instance status changed to `Active` means it is ready!

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/65-active-instance.png)

More information [on resuming an instance.](https://wiki.cyverse.org/wiki/display/atmman/Suspending%2C+Stopping%2C+Rebooting%2C+Resuming%2C+Starting%2C+Moving%2C+and+Deleting+Instances)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)

### Transfer files from shared directory

These `HHMI Soil Samples` are [shared on the CyVerse Data Store](https://wiki.cyverse.org/wiki/display/DEmanual/Sharing+Data+Files+and+Folders) by your instructor. The instructor should have collected your username prior to starting this module. 

1. To check if files have been shared, you will receive a notification of shared data. To view the files using the Discovery Environment (another platform of CyVerse). The [Discovery Environment](https://www.cyverse.org/discovery-environment) a modern web interface for powerful computing, data, and analysis app resources for your scientific analyses.​ They layout of DE includes a Data, Apps and Analyses icons.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/75-de-layout.png) 

2. In the top right corner is the notification and user profile icons.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/80-shared-notification.png)

3. In the previous [Module: Introduction to Cloud Computing](https://github.com/joslynnlee/qiime2/wiki/Module:-Introduction-to-Cloud-Computing), the instance was set-up to run. This assumes you are logged in. In the Atmosphere portal, click on `Open Web Shell`.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/44-launchnewwebshell.png)

4. A new web shell window will pop up. 

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/43-new-webshell1.png)

5. To check if you've connected to the CyVerse Data Store, use the iCommands `ipwd` command after the `command prompt $`. It will show all your current working directory on the CyVerse DataStore. The output printed is the directory `home/CYVERSEUSERNAME`. This examples shows `joslee`.
```
$ ipwd 
``` 
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/69-ipwd-output.png)

6. To transfer files from the user `joslynn`, we can navigate into the directory `home`.

```
$ icd
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/70-icd-home-iplant.png)

7. Once in `home`, we can will be able to view the shared files from `joslynn`:
```
$ ils joslynn
```

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/26-ls-check%20files.png)

8. The output will show the shared directory of interest:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/25-type-ils-test.png)

9. To transfer the shared directory `microbiome-data`, we will use the iCommands `iget` command to get files from the CyVerse Data Store onto our instance. The user `joslynn` has shared the directory `microbiome-data`. Since we will be transferring a directory, the `iget ` command requires the option `-r` which is recursive, to allow items within the directory will be transferred. Type:
```
$ iget -r joslynn/microbiome-data 
```

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/24-iget-files.png)

10. We can list all contents in on our current instance using the `ls` command. Type:
```
ls
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/72-ls-VM-shared.png)

(We don't use `ils` here because we aren't listing items from the CyVerse Data Store)

11. The available file shown is `microbiome-data`. 

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/73-ls-VM-shared-output.png)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)

### Launching a Jupyter Notebook

1. We need to prefix your Docker commands with using `sudo`. Type in the following command after the command prompt `$`:

```
$ sudo usermod -aG docker $USER
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/28-setting-up-docker.png)

2. You will be prompted to enter your CyVerse password. 

**THIS WILL NOT SHOW.** 

Press enter|return.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/29-docker-password.png)

3. We will need to re-login the instance. To first log-out, type:
```
exit
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/30-exit.png)

4. Click on 'Logout'.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/31-new-screen.png)

5. Going back to Atmosphere home screen, click on Open Web Shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/44-launchnewwebshell.png)

6. Type the following command to launch the Jupyter Notebook:
```
ezj
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/32-initialize-JN.png)

7. You will be prompted to enter your CyVerse password. 

**THIS WILL NOT SHOW.** 

Press enter|return.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/33-JN-start.png)

8. This will launch a series of line and the final one is the web address to connect to the Jupyter Notebook.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/34-JN-http.png)

7. Let's copy and paste the web link into a new web browser address. First, highlight the http address in the web shell (black screen).

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/35-JN-home.png)

9. Next, hold down the keys CRTL-ALT-SHIFT. This will pop-up the copy-paste screen for the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/36-JN-data.png)

Learn more about using the Web Shell and Web Desktop [here](https://cyverse.github.io/atmosphere-guides/guacamole_user_guide.html)

10. Any highlighted text within the web shell will be placed inside the editor. In that editor window, copy the test (link).

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/37-webshell-copy.png)

11. Open a new browser tab and paste the web address. 

> Note: This address will change every time you launch a new VM.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/38-webshell-paste.png)

12. The Jupyter Dashboard is the home screen of the Jupyter Notebook that will appear. We should see our directory `microbiome-data` because we transferred it from the CyVerse Data Store to the instance using the `iget` command.

[More information about the Dashboard](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Notebook%20Basics.html)

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/39-JN-home.png)

13. Click on the folder. It will open up for you to see the contents. This interface is useful to navigate within the notebook.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/36-JN-data.png)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)

### Welcome to the Jupyter Notebook

In this section, you can begin to work within the Jupyter Notebook! This Jupyter Notebook is an interactive environment for writing and running code. The notebook is capable of running code in a wide range of languages. However, each notebook is associated with a single kernel. This notebook is associated with the bash kernel. 

This section will highlight important items but follow the instructions within the notebook to practice and learn.

1. On the home screen, there are four notebook, files ending with `.ipynb`. The goal of these next modules are to work through each of these notebooks! We will be working with the `01-Welcome-to-the-Jupyter-Notebook.ipynb`. Click on the title of the notebook to open it up.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/40-filesin-JN.png)

2. You are viewing the top of the notebook. The notebook is an interactive and working document. You can scroll up and down to get an idea the layout of the notebook. 

3. The first thing to do is to make a `copy` of the notebook. This will be the original version and if the other notebook gets messed up, you will at least have the original to work within. You can edit the name if you wish, just know which is the original copy.

Go to `File` --> `Make A Copy`. This will open up a new notebook with `-copy` at the end of the title.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/03-make-a-copy.png)

4. The first block is called a cell. The cell can be two formats for us: `code` and `Markdown`. We are asked to edit the first cell to fill out information. This cell is a `Markdown` cell. Enter edit mode by highlighting the cell and then pressing `ENTER|RETURN` or using the mouse to click on a cell’s editor area. This will change the cell to edit mode. When a cell is in edit mode, is indicated by a green cell border. You can type into the cell, like a normal text editor.

Delete `enter your name(s) here` and add your real name and partner's name (if you have one). To change back, with the cell selected, hold down `SHIFT` and press `ENTER|RETURN`. Update the other sections.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/04-editing-cell.png)

5. Under `What are these cells` we first encounter how to work with a `code` cell. We know it is a code cell because it has a [] 

[More about `code` cells](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Running%20Code.html#)

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/07-code-cell.png)

6. The second type of cell is `Markdown`. Markdown is a popular markup language that is a superset of HTML.

[More about `Markdown` cells](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html)

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/08-markdown-cell.png)

7. To save a hard copy of the Jupyter Notebook, you can `Download as` a `.ipynb` format. To do this, go to `File` --> `Download as` --> `Notebook (.ipynb)`. This will be a format to only open in a Jupyter Notebook reader. This can be shared with others.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/05-download-as-ipynb.png)

8. The Jupyter Notebook may not always save. It is always essential to `Save and Checkpoint`. To do this, go to `File` --> `Save and Checkpoint`. The notebook can be transfer to the CyVerse Data Store.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/Welcome-to-the-Jupyter-Notebook/06-save-and-checkpoint.png)

[More information on Jupyter Notebooks](http://nbviewer.jupyter.org/github/ipython/ipython/blob/3.x/examples/Notebook/Index.ipynb)

[More information on Markdown](https://help.github.com/articles/getting-started-with-writing-and-formatting-on-github/)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)