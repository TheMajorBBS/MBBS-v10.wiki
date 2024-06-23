# Installation
Prior to running the installer, please ensure you have your activation code available as it is required to complete the installation process.  If you do not have an activation code, please request one via the form located at https://www.themajorbbs.com/contact/ - please note this is not an automatic process and your request will be processed as soon as possible.

After entering the provided activation code, you will be presented with the following configuration page:

## System Configuration
![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/0029bd47-3c29-45e8-b2be-c328fe28d0d4)

Complete all fields, noting:

* _The server IP address is your server's internal IP address_
* _The hostname and domain name will be combined to uniquely identify your system_

For example, the official demo site has 'bbs' as the hostname and 'themajorbbs.com' as the domain name.


## Accounting Model
Next, you are required to select the type of system accounting model you wish to apply.  This will define the user classes and sign-up settings for your BBS.  This can be changed at a later time if required.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/5b3b0c6d-a2a6-42de-afdf-006dba2e637b)

Today, most Sysops set their system to Public, allowing anyone to sign-up and use the BBS.  If you wish to run a system that is closed and only available to a small group of people, select Private.


## Installation location
Next, select the destination directory for the installation

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/b4b6044b-ffe9-4395-b5d3-5ecd6ed5e85d)

**It is strongly recommended that you leave the default of C:\BBSV10**

Once the installation is complete, click finish.

# First step - DO NOT SKIP!
Once the installation is complete, you **MUST** set the wgsappgo.exe program in C:\BBSV10 to run as an Administrator.  Failure to do this will cause the BBS not to launch or result in Btrieve errors.  See example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/783b73c2-ca32-406e-aaf8-3d2a31b1545f)

# Start your BBS!
Start your BBS by selecting the icon in Windows and selecting yes when prompted by Windows User Control.

The first time the console launches, the screen will likely be the wrong sized, causing the console to display incorrectly.  To fix this, right-click on the title bar and change the layout options so that the **window size is 80x25** and select **Raster Fonts**.

# The Console Interface - Pending

# Configuration
The Major BBS was designed to be extremely configurable and there are thousands of options available across a range of categories including General, Hardware, Security and Accounting and Text Blocks.

## Setting the number of channels
Initially, your system is setup to have two channels (incoming lines) available to users to connect to.  You can change this in the Hardware Config editor by setting the NUMBR1 option to a maximum of 255. See example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/b5e133a8-a53e-4b1d-8286-faa3b99aa9fd)
