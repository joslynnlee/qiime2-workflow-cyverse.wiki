# Introduction

In this lesson, we be setting up files to run in the `scratch` directory of our CyVerse Instance. Once this is complete, we will be ready to run a full QIIME2 analysis from start to finish.

* understand the `home` and `root` directories
* apply knowledge of UNIX commands to transfer data and viewing files
* navigating filesystems

-------
### Understanding the CyVerse Instance

In the Jupyter Notebook `03-Setting-Up-The-System`, we will run all computational processes in the `/scratch` directory instead of our `home` directory on our virtual machine.

Below is the file system of our virtual machines using CyVerse's Atmosphere Cloud Computing.

<img src="https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/filesystem-setup.jpg" width="500" height="500">

The notebook will run through information about moving files and running in the background verses the Jupyter Notebook on a few steps.

We will set-up our larger calculations to run in the `/scratch` directory. A `tmp` folder will need to be created. Once these are done, we can work in QIIME2!

We incorporate practice commands in the previous notebooks and build upon those examples.

1. Follow the steps from [Launching a Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#welcome-to-the-jupyter-notebook)

These are direct instructions to follow to set-up the Jupyter environment on our virtual machines. This continues from the previous instructions of being logged into the virtual machine through the Web Shell.

2. Starting in the Atmosphere portal, click on Open Web Shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/44-launchnewwebshell.png)

3. When the prompt is ready, type the following command `ezj`:
```
$ ezj
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/32-initialize-JN.png)

4. You will be prompted to enter your CyVerse password. **THIS WILL NOT SHOW AS YOU TYPE.** Press enter|return.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/33-JN-start.png)

5. This will launch a series of lines and the final one is the http web address to connect to the Jupyter Notebook.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/34-JN-http.png)

Let's copy and paste the web address into a new web browser address! 

6. First, using your mouse to highlight/select the http address in the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/35-JN-home.png)

7. Next, hold down the keys CRTL-ALT-SHIFT. This will pop-up the editor panel to copy-paste from the console screen from the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/36-JN-data.png)

Learn more about using the Web Shell and Web Desktop [here](https://cyverse.github.io/atmosphere-guides/guacamole_user_guide.html)

8. Any highlighted text within the web shell will be placed inside the editor panel. In the editor panel, copy the http address.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/37-webshell-copy.png)

9. Open a new browser tab and paste the web address. 

> Note: This address will change every time you launch a new VM.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/38-webshell-paste.png)

10. We will now upload the latest Jupyter Notebook onto our virtual machine. 

The raw file is located on Github: [03-Setting-Up-System.ipynb](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/03-Setting-Up-System%20.ipynb)

To directly download the file onto your virtual machine, we will use the `wget` command. This can be done directly on our virtual machine by launching a new terminal.

11. Go the Jupyter Notebook home page (web link above). On the right side of the screen, find the New button. Click on New and toggle down to `Terminal`.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/JN-open-terminal.png)

This opens up a terminal inside our virtual machine|instance.
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/JN-terminal-screen.png)

12. Navigate to into the `microbiome-data` directory using the `cd` command:
```
$ cd microbiome-data
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/13-cd-directory.png)

13. Use the `ls` command to view the contents in `microbiome-data` directory:
```
$ ls
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/14-list-contents.png)

The `wget` command usage requires a URL. The URL is: https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/03-Setting-Up-System%20.ipynb

14. Enter the command below to download the file.
```
$ wget https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/03-Setting-Up-System%20.ipynb
```
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/15-wget.png)

15. The printed output will confirm the transfer rate and time for the download to complete.
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-set-up-system/13-wget-completed.png)

16. Open the newly downloaded `03-Setting-Up-System.ipynb` Jupyter Notebook and begin working in that one!