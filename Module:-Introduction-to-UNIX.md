# Introduction

In this lesson, we will learn how to run useful code in Jupyter Notebooks and learn how to navigate our filesystem on our CyVerse Atmosphere Instance.

* What is a command shell and why should we use one?
* Learn how to explain how the shell relates to the keyboard, screen, the operative system and programs
* Become comfortable in navigating filesystems
* learn new UNIX commands to use in data transfers, viewing files and running QIIME2

-------
Jump to Sections:

1. [Why should you learn to use the command shell for bioinformatics?](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-Introduction-to-UNIX/_edit#why-should-you-learn-to-use-the-command-shell-for-bioinformatics)
2. [Working through the `UNIX Basics` Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-Introduction-to-UNIX/_edit#working-through-the-02-unix-basics-learning-jupyter-notebook)

-------
### Why should you learn to use the command shell for bioinformatics?

- Many bioinformatics tools can only be used through a command line interface, or have extra capabilities in the command line version that are not available in the GUI.

- In bioinformatics you often need to do the same set of tasks with a large number of files. This leads to automate those repetitive tasks in a less error-prone manner. When humans do the same thing a hundred different times (or even ten times), they’re likely to make a mistake. Your computer can do the same thing a thousand times with no mistakes.

- When you carry out your work in the command-line (rather than a GUI), your computer keeps a record of every step that you’ve carried out, which you can use to re-do your work when you need to.

- Many bioinformatic tasks require large amounts of computing power and **can’t realistically** be run on your own machine. These tasks are best performed using remote computers or cloud computing, which can only be accessed through a shell.

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-Introduction-to-UNIX/_edit#introduction)

### Working through the `02-UNIX-Basics-Learning` Jupyter Notebook

Note: This notebook can be done in class or individually at your own pace.

_TIPS:_ 

* Commands are CASE-SENSITIVE, double-check your input string of text before running the code cells.
* Working in pairs is strongly recommended.
* Using colored sticky notes to interact with the instructor is helpful. `Red` indicates "I'm stuck" or "I'm encountering a problem" while `Green` is "I'm on task" and "I am following along".
* Let the instructor know if you cannot see the screen from your viewpoint.
* The exercises are meant to have you think through problems you may encounter. At least try to think of a solution before looking at the solutions.

Learn about more [UNIX lessons](http://swcarpentry.github.io/shell-novice/)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module%3A-Introduction-to-UNIX/_edit#introduction)

1. We will follow steps from [Launching a Jupyter Notebook](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/Module:-Introduction-to-Jupyter-Notebook#welcome-to-the-jupyter-notebook)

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

6. Let's copy and paste the web address into a new web browser address. First, highlight/select the http address in the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/35-JN-home.png)

7. Next, hold down the keys CRTL-ALT-SHIFT. This will pop-up the copy-paste screen for the web shell.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/36-JN-data.png)

Learn more about using the Web Shell and Web Desktop [here](https://cyverse.github.io/atmosphere-guides/guacamole_user_guide.html)

8. Any highlighted text within the web shell will be placed inside the editor panel. In that editor panel, copy the http address.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/37-webshell-copy.png)

9. Open a new browser tab and paste the web address. 

> Note: This address will change every time you launch a new VM.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/38-webshell-paste.png)

10. On the home screen, there is a listing of notebooks (files ending with `.ipynb`). For this modules we will start with the `02-UNIX-basics-learning.ipynb`. Click on the title of the notebook to open it up.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/40-filesin-JN.png)

11. Begin working the the lesson in the Jupyter Notebook!