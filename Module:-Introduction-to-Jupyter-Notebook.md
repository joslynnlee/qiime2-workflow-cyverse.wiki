# Introduction

In this lesson, we will learn how to use Jupyter Notebooks on our launched CyVerse Atmosphere Instance.

* reconnect to an suspended instance
* learn transfer data from CyVerse Data Store to the instance
* familiarize yourself with Jupyter Notebooks

-------
Jump to Sections:

1. [Resuming an Instance](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#restarting-up-instance)
2. [Transfer files from shared directory](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#transfer-files-from-shared-directory)
3. [Launching a Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#launching-a-jupyter-notebook)
3. [Welcome to the Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#welcome-to-the-jupyter-notebook)

-------
_It is recommended to follow the instructions below directly._

### Resuming up Instance

To conserve allocation units (AUs), an instance can be suspended. A suspended instance allows you to save your instance state, without using allocated time, and then restore it to active status later. Although allocation time is not used for the suspended instance, CPU and memory resources remain allocated for the instance and thus cannot be used for other instances. To get the instance out of the `suspended` state, it will need to be `active`.

1. Click `Projects` on the menu bar to view available Projects. Open the necessary project, here `qiime analysis`, with the xlarge3 instance to `resume`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/60-projects.png)

2. Find the checkbox next to the instance named ``Qiime2 2018.11-JupyterLab` to resume. Check the box.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/61-checkbox-instance.png)

3. Click the `Resume` icon (play triangle icon) at the top right.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/62-click-resume-instance.png)

4. After reading the message, select `Yes` to resume this instance. 

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/63-click-yes-instance.png)

5. The instance status changes to Suspended - resuming.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/64-instance-resuming.png)

6. When the instance status changes to `Active`, it means our virtual machine is ready!

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/65-active-instance.png)

More information [on resuming an instance.](https://wiki.cyverse.org/wiki/display/atmman/Suspending%2C+Stopping%2C+Rebooting%2C+Resuming%2C+Starting%2C+Moving%2C+and+Deleting+Instances)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)

### Transfer files from shared directory

These `HHMI Soil Samples` have been [shared on the CyVerse Data Store](https://wiki.cyverse.org/wiki/display/DEmanual/Sharing+Data+Files+and+Folders) by the instructor. The instructor should have collected your username prior to starting this module. The following steps will identify the location on the CyVerse Data Store using iCommands.

1. To check if files have been shared, you will receive a notification of shared data. To view the files using the Discovery Environment (another platform of CyVerse). The [Discovery Environment](https://www.cyverse.org/discovery-environment) a modern web interface for powerful computing, data, and analysis app resources for your scientific analyses.​ They layout of DE includes a Data, Apps and Analyses icons.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/75-de-layout.png) 

2. In the top right corner is the notification and user profile icons.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/80-shared-notification.png)

In the previous [Module: Introduction to Cloud Computing](https://github.com/joslynnlee/qiime2/wiki/Module:-Introduction-to-Cloud-Computing), the instance was already set-up to run. The following directions assume you are logged in and set up iCommands. 

3. In the `qiime analysis` project instance details, the right side contains buttons with options for the instance state. Click on `Open Web Shell`. The web shell will allow us to interact with our virtual machine. This is will open in a new browser window.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/44-launchnewwebshell.png)

**The follow section will avoid detail into the UNIX commands we are using. This will make more sense within the Module: UNIX Basics. We first need to transfer the data files and jupyternotebooks on to our virtual machine.**

4. A new web shell window screen will have the `Welcome to Atmosphere` and `$` prompt sign. When the prompt `$` sign is available on the console, it is ready to accept commands on the command line.

> Note: To interact with the web shell, the keyboard can only be used. For example, the mouse won't get you to the middle of the text, use the left and right arrow keys to move in between.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/43-new-webshell1.png)

5. To test if you've connected to the CyVerse Data Store, type the iCommand print working directory `ipwd` after the `command prompt $`. Press enter. 

The output printed is the directory `home/CYVERSE-USERNAME`. In the example below, it shows `joslee`. This is the current working directory on the CyVerse DataStore. 

> Note: From these lessons or from other source, do not type the prompt `$`, only the commands that follow it.

```
$ ipwd 
``` 
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/69-ipwd-output.png)

6. To transfer files from the user `joslynn`, we can navigate into the directory `home`.

Note: the `cd` command will change the directory. The `..` indicated the directory above. This command will be covered in detail of the `Module: Unix Basics`.
```
$ icd ..
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/70-icd-home-iplant.png)

7. Once in `home`, we will be able to view the shared files from user `joslynn` by typing:
```
$ ils joslynn
```
> Note: `joslynn` shared a directory with us called `microbiome-data`.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/26-ls-check%20files.png)

8. The output printed will show the shared directory of interest:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/25-type-ils-test.png)

9. To transfer the shared directory `microbiome-data`, we will use the iCommand `iget` to get files from the CyVerse Data Store onto our instance. The user `joslynn` has shared the directory `microbiome-data`. Since we will be transferring a directory, the `iget ` command requires the option `-r` which is recursive, to allow items within the directory to be transferred. Type:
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

11. The available directory shown is `microbiome-data`. 

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/73-ls-VM-shared-output.png)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)

### Launching a Jupyter Notebook

These are direct instructions to follow to set-up the Jupyter environment on our virtual machines. This continues from the previous instructions of being logged into the virtual machine through the Web Shell.

1. We need to prefix the Docker environment to run Jupyter notebooks. We do this using `sudo` command. Type in the following command after the command prompt `$` and press enter|return:

> Note: Steps 1 - 3 only needs to be done once, the first time launching a Jupyter Notebook.
```
$ sudo usermod -aG docker $USER
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/28-setting-up-docker.png)

2. You will be prompted to enter your CyVerse password. **THIS WILL NOT SHOW.** Press enter|return.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/29-docker-password.png)

3. We will need to re-login the instance. To first log-out, type:
```
exit
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/30-exit.png)

4. Click on 'Logout' or close the web browser for the web shell.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/31-new-screen.png)

5. Going back to Atmosphere portal, click on Open Web Shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/44-launchnewwebshell.png)

6. When the prompt is ready, type the following command `ezj`:
```
$ ezj
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/32-initialize-JN.png)

7. You will be prompted to enter your CyVerse password. **THIS WILL NOT SHOW.** Press enter|return.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/33-JN-start.png)

8. This will launch a series of lines and the final one is the http web address to connect to the Jupyter Notebook.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/34-JN-http.png)

9. Let's copy and paste the web address into a new web browser address. First, highlight/select the http address in the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/35-JN-home.png)

10. Next, hold down the keys CRTL-ALT-SHIFT. This will pop-up the copy-paste screen for the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/36-JN-data.png)

Learn more about using the Web Shell and Web Desktop [here](https://cyverse.github.io/atmosphere-guides/guacamole_user_guide.html)

11. Any highlighted text within the web shell will be placed inside the editor panel. In that editor panel, copy the http address.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/37-webshell-copy.png)

12. Open a new browser tab and paste the web address. 

> Note: This address will change every time you launch a new VM.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/38-webshell-paste.png)

13. The Jupyter Dashboard is the home screen of the Jupyter Notebook that will appear. We should see our directory `microbiome-data` because we transferred it from the CyVerse Data Store to the instance using the `iget` command. This is another way to interact with our virtual machine we launched.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/39-JN-home.png)

[More information about the Dashboard](http://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Notebook%20Basics.html)

14. Click on the `microbiome-data` directory/folder. It will open up to the contents available. This interface is useful to navigate within the Jupyter Lab.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/36-JN-data.png)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#introduction)

### Welcome to the Jupyter Notebook

In this section, you can begin to work within the Jupyter Notebook! This Jupyter Notebook is an interactive environment for writing and running code. Code can be UNIX or python depending on which kernel is running. This can be identified in the top right corner. Bash or python is the language accessible for the notebook running. These notebooks are very different than using the web shell/console. Below assumes you have the Jupyter Notebook running from the web address. The section highlights the important items within the notebook to practice and learn.

1. On the home screen, there is a listing of notebooks (files ending with `.ipynb`). The goal of these next modules are to work through each of these notebooks! We will start with the `01-Welcome-to-the-Jupyter-Notebook.ipynb`. Click on the title of the notebook to open it up.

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