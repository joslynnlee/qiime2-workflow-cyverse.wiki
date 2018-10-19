# Introduction

In this lesson, we will be connecting to the cloud computing resource Atmosphere on CyVerse!

* learn basic concepts of about cloud computing to understand a remote and local server
* launch a virtual machine
* transfer data from CyVerse Data Store to the virtual machine
-------
Jump to Sections:

1. [Getting Acquainted with CyVerse](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#getting-acquainted-with-cyverse)
2. [Launch an Instance in Atmosphere](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#launch-an-instance-in-atmosphere)
3. [Initialize iCommands](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#initialize-icommands)
4. [Suspending an Instance](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#suspending-an-instance)
-------

### Getting acquainted with CyVerse

Cyberinfrastructure (also known as CI or computational infrastructure) provides solutions to the challenges of large-scale computational science. Just as physical infrastructure such as laboratories makes it possible to collect data, the hardware, software, and people that comprise cyberinfrastructure make it possible to store, share, and analyze data. Using cyberinfrastructure, teams of researchers can attempt to answer questions that previously were unapproachable because the computational requirements were too large or too complex.

[CyVerse](http://www.cyverse.org/) provides life scientists with powerful computational infrastructure to handle huge datasets and complex analyses, thus enabling data-driven discovery. Our extensible platforms provide data storage, bioinformatics tools, image analyses, cloud services, APIs, and more.

CyVerse is funded by the National Science Foundation’s Directorate for Biological Sciences. 

In this section, we will learn how to sign up and login into CyVerse accounts. Once we are logged in, we will use Atmosphere's Cloud Computing resources. [Learn more details about Atmo here](https://pods.iplantcollaborative.org/wiki/display/atmman/About+Atmosphere).

_How to sign up for a CyVerse account_

(If you already have an account, scroll to the next section)

1. Go to : https://user.cyverse.org/register. This will pop-up the window below:
 
![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse1.png)

2. Enter your the following information below and **click Next**.
* first name
* last name
* decide on a username
* enter an email with a ‘.edu’ association

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse1-name.png)

3. Next, enter the following information and **click next**.

* Company/Institution: your home institution 
* Department: affiliation to a department
* Occupation: select student or College Staff (if graduated)
* The research area selected can be ‘Biochemistry and Molecular Structure and Function’.
* The funding agency: for the Montana data, National Science Foundation can be selected.

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse2-info.png)

4. Enter demographics as much as you prefer:

* Country: USA
* Region: state
* Gender Identity:
* Ethnicity:
* How did you hear about us?

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse3-name.png)

5. If you are successful, you will get an email and this page:

![](https://github.com/joslynnlee/qiime2/blob/master/images-cyverse-signup/cyverse4-finish.png)

_Login to CyVerse to start Atmosphere_

1. If you've already registered for a CyVerse account, you can login through the website: https://user.cyverse.org/. **Click on Login**.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/01-login.png)

2. The login page will request username and password. **Click on Login.**

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/02-sign-in.png)

_What is Atmosphere?_

Atmosphere addresses the growing needs for highly configurable and customized computational infrastructure to support research efforts in life sciences. A cloud computing platform designed to provide easy access to preconfigured, frequently used analysis routines, relevant algorithms, and datasets in an easy to use web application, Atmosphere is designed to accommodate data-intensive computational tasks.

_If you haven't requested access for Atmosphere, that will need to be done before this step. [More questions, see Atmosphere.](https://pods.iplantcollaborative.org/wiki/display/atmman/About+Atmosphere)_

3. Click the `LAUNCH` button next to Atmosphere.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/03-cyverse-launch-atmo.png)

[Return to top](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#introduction)

### Launch an Instance in Atmosphere

After logging in to Atmosphere, your home screen — your Dashboard — opens, displaying several overview sections. It is your main control panel for accessing the different features.

The menu bar at the top of the screen help you navigate the different features of Atmosphere.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/04-atmo-home.png)

Using the algorithms in QIIME2, we will need the largest virtual machine. The [default allocation](https://pods.iplantcollaborative.org/wiki/display/atmman/Requesting+More+Atmosphere+Resources):

> The default new user resource allocation is 168 AUs (Atmosphere Units), 16 CPUs, 128GB RAM. For more information on allocations for each provider, see Allocation Policies on the CyVerse website.

If we tried to set-up an instance, we couldn't have enough CPU and memory:
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/08a-not-enough-resources.png)

4. We will need to request more CPU and Memory. On the Atmosphere home screen, find the 'Need more?' blue button:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/08b-requesting-resource-button.png)

5. The form requests what resources we require (top box) and why (bottom box). In the future, requesting Allocation Units (AU) will go through this form. Below is the empty form:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/08c-Request-resources-form.png)

6. We will need more than 16 CPUs and 128 GB Memory. For now, we will fill out the form with the following details in the image below. We will request 18 CPUs and 130 GB Memory. This request may take a few minutes or hours. An email will be sent once your request is approved.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-setting-up/08d-Request-resources-form-filled.png)

As we wait for approval. let's start a project! A project is the landing place for the resources – the instances, volumes, images, and links – you use in your work. Each instance must be contained in only one project and a project can have more than one instance or one volume.

_[More information on Projects.](https://pods.iplantcollaborative.org/wiki/display/atmman/Using+Projects)_

10. Click on the menu bar `Project` tab. The screen will pop-up. Click on the blue button on the right side is `CREATE NEW PROJECT`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/11-create-project.png)

11. A new window will pop up:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/12-project-info.png)

12. Fill out the boxes with the information below. Once done, click the `CREATE` button.

> `Project Name:` qiime
> 
> `Description:` running a 16S analysis using QIIME2 on samples; first try!
_It is strongly encouraged to fill out more details on the description. This will help answer questions later._
>

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/13-fill-in-project-info.png)

13. Once a project is created, click on the `Image` tab in the top menu bar. Under the search box (filled in with _search across image name, tag or description_), enter `qiime2`:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/05-launch-instance.png)

_What is an image?_

An image is a template for an instance that exists on a virtual machine (VM). Images contain the installed operating system, software, and configuration that is required for use with that setup.

_What is a virtual machine?_

A virtual machine is a virtualized environment that behaves like a separate computer system. The VM runs on a remote server on CyVerse’s Atmosphere that we set-up as an instance. Communication with the VM is performed on the command line or in Jupyter Notebooks.

14. Under `All Images`, the first hit of `Qiime2 2018.4-Jupyter Notebook` is what we want. Click on the text to select:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/06-image-search.png)

15. The new page will give a more detailed description about the `image`. Click on `LAUNCH` to select this image.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/07-select-image.png)

Now that we have selected the image preloaded with the Linux operating system and QIIME2 program, we need to allocate this to a `project` and `instance`.

_What is an instance?_ 

An instance, in the Atmosphere world, is a VM image that has been launched. Each instance is a specific VM that exists on a physical compute node, with its own dedicated RAM, CPUs, and disk space.

16. Next, we will need to set up our own virtual machine | instance, here are the basic parameters we need to consider:

> **Basic Info**
> 
> `Instance Name`: Enter the name for the instance.
> 
> `Base Image Version`: Select the base image version of the image to use.
> 
> `Project`: Select a project to put all items.
> 
> **Resources**
> 
> `Allocation Source`: username
> 
> `Provider`: The CyVerse Cloud – Marana cloud provider is available for all users. This is the general-purpose default provider.
> 
> `Instance Size`: Instance size is set by default to the smallest amount available in each provider.
> 
> `Allocation Use`: The instance size you select determines how much of your resource allocation you use.
> 
> `Resources Instance Will Use`: The instance size you select determines how much of your resource instance allocation you use. In this example, we have a 'tiny' instance.
> 
> `A total of X of X allocation GBs of Units`: The size you select determines how much of your resource allocation you have available and it will use.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/08-fill-in-instance.png)

17. In order to run the program's algorithms, we require the largest instance size - xlarge3 (CPU:16, Mem: 128 GB, Disk:1200 GB). Once everything is filled in like below, click on `LAUNCH INSTANCE`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/09-launch-instance.png)

18. Once we've got the necessary VM setup, we can watch the status go from `building` to `active`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/10-building.png)

> Note: All new and existing users will have a 168 AUs starter allocation, enough time to continuously run a 1 CPU-core instance for 1 week. Users who exceed their allocation will have their instances suspended until their allocation is refreshed. Additional allocation can be obtained using the 'Request more resources' form within Atmosphere, which will be reviewed by an allocation committee. Your resource usage is determined by the cumulative amount of CPUs, RAM, and Atmosphere Units (AUs), or a combination of the three. One AU is roughly equivalent to one CPU-hour, or one CPU-core used per hour. For example, a 16-core instance running for one hour uses 16 AUs. 

19. You've been successful when the `active` status shows:

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/14-status-active.png)

[Return to top](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#introduction)

### Initialize iCommands

Now that our `instance` is `active` we can remote login to access the compute resources. iCommands is a collection of commands for Linux and Mac OS operating systems that are used in the iRODS system to interact with the [CyVerse Data Store](https://pods.iplantcollaborative.org/wiki/display/DS/Data+Store+Intro). Many commands are very similar to Unix utilities. For example, to list files and directories, in Linux you use `ls`, but in iCommands you use `ils`. iCommands must be installed and configured for your `instance` system. We will now begin to work in a shell environment. To get this started, we will go through the motions and this will make more sense as we continue to work on our instance!

1. In the Atmosphere page for our instance `qiime`, we can login through the Open Web Shell. Under the `Delete` button is `Links` with the button `Open Old Web Shell`. Click on `Open Old Web Shell`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/15-open-old-web-shell.png)

2. The following open screen will pop-up. This black screen is the terminal or shell. Here string of characters, symbols and numbers will be entered after the command prompt `$`. Find it under the `Welcome to Atmosphere`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/16-opening-screen.png)

3. After the command prompt `$`, type in the command below and press `enter`.
```
$ iinit
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/17-initialize-icommands.png)

4. This will initialize iCommands and prompt you to answer a few questions. First, enter `Enter the host name (DNS) of the server to connect to:` . Type in the command below and press the `return|enter` key.

```
data.iplantcollaborative.org
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/18-set-up-icommands1.png)

5. The next question is to `Enter the port number`, type in the command below and press the `return|enter` key.
```
1247
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/19-set-up-icommands2.png)

6. Enter your CyVerse username, below is an example. Press the `return|enter` key.

```
_enter-your-username_
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/20-set-up-icommands3.png)

7. `Enter your irods zone:` When done, press the `return|enter` key.
```
iplant
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/21-set-up-icommands4.png)

8. Enter your current iRODS password. **NOTICE: THIS WILL NOT SHOW WHILE YOU TYPE.** When done entering your password, press the `return|enter` key.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/22-set-up-icommands5.png)

9. If you are success entering all items, you should get a return prompt.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/23-set-up-icommands6.png)

10. If you want to test the connection with the Data Store to your Instance, type:
```
ils
```
You will see a list of available directories in your CyVerse account. If you want to transfer files or directories from the [Data Store](https://pods.iplantcollaborative.org/wiki/display/DS/Data+Store+Intro), that can be found [here](https://pods.iplantcollaborative.org/wiki/display/DS/Using+iCommands).

[Return to top](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#introduction)

### Suspending an Instance

Our instance is very large and will use up our Allocation Units (AU) very quickly. We can always request more AUs if needed. (See Request Resources Form as from above) If you are not moving on to the next module, you should `Suspend` your image.

> A suspended instance allows you to save your instance state, without using allocated time, and then restore it to active status later. Although allocation time is not used for the suspended instance, CPU and memory resources remain allocated for the instance and thus cannot be used for other instances.

1. Click Projects on the menu bar and then click to open the project with the instance to suspend.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/60-projects.png)

2. Click the checkbox for the active instance to suspend.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/61-checkbox-instance.png)

3. Click Suspend at the top right.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/53-check-box-suspend.png)

4. Click yes to the prompt.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/54-click-yes-suspend.png)

5. The status changes to Active - suspending.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/55-instance-suspending.png)

6.  The status will change to Suspended, and the IP address changes to 0.0.0.0 or N/A to indicate it is now unassigned. This process may take up to 30 minutes to complete so please be patient.
You may resume (up to the limit specified in Allocation Policies) or delete the instance at any time.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/51-suspended.png)

7. The iRODS set-up will remain on the Instance. Log-in to Atmosphere the next time you return and follow the [Module: Introduction to the Jupyter Notebook](https://github.com/joslynnlee/qiime2/wiki/Module:-Introduction-to-Jupyter-Notebook) to see how to connect.

[Return to top](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Cloud-Computing/_edit#introduction)