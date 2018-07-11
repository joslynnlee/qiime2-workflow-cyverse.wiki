# Introduction

In this lesson, we will learn how to use Jupyter Notebooks on our CyVerse Atmosphere Instance.

* reconnect to an suspended instance
* learn transfer data from CyVerse Data Store to the instance
* familiarize yourself with Jupyter Notebooks

-------
Jump to Sections:

1. [Restarting an Instance](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#restarting-up-instance)
2. [Transfer files from shared directory](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#transfer-files-from-shared-directory)
3. [section3](https://github.com/joslynnlee/qiime2/wiki/Module%3A-Introduction-to-Jupyter-Notebook/_edit#transfer-files-from-shared-directory)

-------
### Restarting up Instance

To conserve allocation units (AUs), an instance can be suspended. The instance will need to be `resumed`.
Resuming a suspended instance

1. Click Projects on the menu bar and then click to open the project, here `qiime`, with the instance to resume.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/60-projects.png)

2. Click the checkbox for the suspended instance to resume.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/61-checkbox-instance.png)

3. Click Resume at the top right.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/62-click-resume-instance.png)

4. After reading the message, click Yes, resume this instance. 

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/63-click-yes-instance.png)

5. The instance status changes to Suspended - resuming.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/64-instance-resuming.png)

6. The instance status changed to `Active` means it is ready!

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/65-active-instance.png)

More information [on resuming an instance.](https://wiki.cyverse.org/wiki/display/atmman/Suspending%2C+Stopping%2C+Rebooting%2C+Resuming%2C+Starting%2C+Moving%2C+and+Deleting+Instances)

### Transfer files from shared directory

These `Montana Water Samples` are [shared on the CyVerse Data Store](https://wiki.cyverse.org/wiki/display/DEmanual/Sharing+Data+Files+and+Folders) by your instructor. The instructor should have collected your username prior to starting this module.

1. In the previous [Module: Introduction to Cloud Computing](https://github.com/joslynnlee/qiime2/wiki/Module:-Introduction-to-Cloud-Computing), the instance was set-up to run. This assumes you are logged in and have launched your `Open Old Web Shell`.

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/15-open-old-web-shell.png)

2. To check if you've connected to the CyVerse Data Store, use the iCommands `ils` list command after the command `prompt`. It will show all the available directories found in the CyVerse DataStore.

```
$ ils
``` 

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/25-type-ils-test.png)

3. To transfer the shared directory `microbiome-data-MT2016`, we will use the iCommands `iget` command to get files from the CyVerse Data Store onto our instance. Since we will be transferring a directory, the `iget ` command requires the option `-r` which is recursive, to allow items within the directory will be transferred. Type:
```
$ iget -r microbiome-data-MT2016
```

![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/24-iget-files.png)

4. We can list all contents in on our current instance using the `ls` command. Type:
```
ls
```
![](https://github.com/joslynnlee/qiime2/blob/master/images-setting-up/27-see-directory.png)

5. The available file shown is `microbiome-data-MT2016`. 


