In this lesson, we will be connecting to the cloud computing resource Atmosphere on CyVerse!

* learn basic concepts of about cloud computing to understand a remote and local server
* launch a virtual machine
* transfer data from CyVerse Data Store to the virtual machine

### Lesson 1 - Getting acquainted with CyVerse

In this section, we will learn how to sign up and login into CyVerse accounts. Once we are logged in, we will use Atmosphere's Cloud Computing resources. [Learn more details about Atmo here.](https://pods.iplantcollaborative.org/wiki/display/atmman/About+Atmosphere).

_How to sign up for a CyVerse account_

Go to : https://user.cyverse.org/register.

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse1.png)

Enter your first name, last name, decide on a username and email with a ‘.edu’ association. 
**Click Next.**

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse1-name.png)

For Institution, you may type the follow:

* Company/Institution: your home institution 
* Department add in HHMI
* For Occupation, select student or College Staff (if graduated). 
* The research area selected can be ‘Biochemistry and Molecular Structure and Function’.
* The funding agency selected can be National Science Foundation (NSF).
**Click Next.**


![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse2-info.png)

Enter Demographics:

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse3-name.png)

If you are successful, you will get an email!

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse4-finish.png)

_Login to CyVerse to start Atmosphere_

Go to : https://user.cyverse.org/. **Click on Login**

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/01-login.png)

The login page will request username and password. **Click on Login.**

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/02-sign-in.png)

_What is Atmosphere?_

Atmosphere addresses the growing needs for highly configurable and customized computational infrastructure to support research efforts in life sciences. A cloud computing platform designed to provide easy access to preconfigured, frequently used analysis routines, relevant algorithms, and datasets in an easy to use web application, Atmosphere is designed to accommodate data-intensive computational tasks.

_If you haven't requested access for Atmosphere, that will need to be done before this step. [More questions, see Atmosphere.](https://pods.iplantcollaborative.org/wiki/display/atmman/About+Atmosphere)_

Click the `LAUNCH` button next to Atmosphere.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/03-cyverse-launch-atmo.png)

### Lesson 2 - Launch an Instance in Atmosphere

After logging in to Atmosphere, your home screen — your Dashboard — opens, displaying several overview sections. It is your main control panel for accessing the different features.

The menu bar at the top of the screen help you navigate the different features of Atmosphere.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/04-atmo-home.png)

Let's start a project! A project is the landing place for the resources – the instances, volumes, images, and links – you use in your work. Each instance must be contained in only one project and a project can have more than one instance or one volume.

Click on the menu bar `Project` tab. The screen will pop-up. Click on the blue button on the right side is `CREATE NEW PROJECT`.

_[More information on Projects.](https://pods.iplantcollaborative.org/wiki/display/atmman/Using+Projects)_

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/11-create-project.png)

A new window will pop up:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/12-project-info.png)

Fill out the boxes with the information below:

`Project Name:` qiime

`Description:` running a 16S analysis using QIIME2 on Montana water samples; first try!
_It is strongly encouraged to fill out more details on the description. This will help answer questions later._

Once done, click the `CREATE` button.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/13-fill-in-project-info.png)

Once a project is made, click on the `Image` tab in the top menu bar:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/05-launch-instance.png)

_What is an image?_

An image is a template for an instance that exists on a virtual machine (VM). Images contain the installed operating system, software, and configuration that is required for use with that setup.

_What is a virtual machine?_

A virtual machine is a virtualized environment that behaves like a separate computer system. The VM runs on a remote server on CyVerse’s Atmosphere that we set-up as an instance. Communication with the VM is performed on the command line or in Jupyter Notebooks.

Under the search box (filled in with _search across image name, tag or description_), enter `qiime2`:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/06-image-search.png)

Under `All Images`, the first hit of `Qiime2 2018.4-Jupyter Notebook`is what we want. Click on the rectangle:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/07-select-image.png)

The new page will give a more detailed description about the `image`. Click on `LAUNCH` to select this image.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/07-select-image.png)

Now that we have the image preloaded with the OS and QIIME2 program, we need to allocate this to a `project` and `instance`.

_What is an instance?_ 

An instance, in the Atmosphere world, is a VM image that has been launched. Each instance is a specific VM that exists on a physical compute node, with its own dedicated RAM, CPUs, and disk space.

We will need to set up our own virtual machine | instance, here are the basic parameters we need to consider:

**Basic Info**

Instance Name:

Base Image Version:

Project:

**Resources**

Allocation Source:

Provider:

Instance Size:

Allocation Use:

Resources Instance Will Use:

A total of X of X allocation GBs of Units:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/08-fill-in-instance.png)

10. In order to run the programs algorithms we require the largest instance size - xlarge3 (CPU:16, Mem: 128 GB, Disk:1200 GB). Once everything is filled in like below, click on `LAUNCH INSTANCE`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/09-launch-instance.png)

Once we've got the necessary VM setup, we can watch the status go from `building` to `active`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/10-building.png)

### Lesson 3 - Initialize iCommands

