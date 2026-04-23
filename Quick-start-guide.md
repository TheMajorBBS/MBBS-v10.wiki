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

# The Console Interface
Once your BBS starts, you will see the original console interface. See example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/3e709d1f-3248-44e4-810c-6bff0b2f7a81)

The console is laid out with the channel statuses on the left, the most recent audit trail (system) events in the middle and the different screens available on the right.

To navigate around the console, you will use a combination of TAB, F1-F10 and the arrow keys.  **In order for the arrow and page-up/page-down keys to work correctly you must use a keyword will a full keypad and NUMLOCK must be off.**

Using TAB cycles through the screens, while the F1-F10 buttons allows you to perform certain actions such as post credits, get details on specific users or logging on to the system using a local session (F7).

To shutdown the BBS press F10, then F9, then F10 then enter. 

# Configuration
The Major BBS was designed to be extremely configurable and there are thousands of options available across a range of categories including General, Hardware, Security and Accounting and Text Blocks.

## Setting the number of channels
Initially, your system is setup to have two channels (incoming lines) available to users to connect to.  You can change this in the Hardware Config editor by setting the NUMBR1 option to a maximum of 255. See example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/b5e133a8-a53e-4b1d-8286-faa3b99aa9fd)

## Enabling or Disabling modules
If you wish to enable/disable specific modules, run WGSDMOD.EXE from the BBS installation directory.  You will see two lists, the one on the left lists modules that are currently enabled, and the one on the right lists disabled modules. See below example.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/8d6d719d-d77d-4dfa-8f8e-97df01ae8f8f)

Use TAB to move between the two lists, highlight the module you wish to enabled/disable and press enter - it will be moved to the other side.  Once complete, use ALT-X to exit.

**Note: DO NOT enable any of the pre-disabled (such as ActiveHTML, C/S, Worldwide Web, etc) as these have been removed in MBBS v10.  Doing so will cause your BBS to crash.**

## Editing Menus
In order to edit the system menus, run WGSRUNMT.EXE from the BBS installation directory.  The current menu system will be presented in a hierarchical view as seen in the example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/01e020a5-a89a-4c1d-a411-f44a63b7dce9)

There are many options available in the Menu Tree Editor and it is recommended that you read the relevant pages from the MBBS Operators guide here: 
[Menu Tree Design.pdf](https://github.com/user-attachments/files/16138120/Menu.Tree.Design.pdf)

An example of creating a Menu option for Games and adding a the Battledroids game would be (requires Battledroids to be in your BBS installation directory).

With the TOP menu item selected, press F2 to edit the menu, then find a free entry (using the arrow keys to navigate we are using position 12) and press G (for games). An edit menu option screen will be displayed with the character already set to G, type Games in the description, leave the key fields blank if you want everyone to access the menu, type in a name for the new page (in this example we use GAMES) and then select Save. See below example.
![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/dbd9a9f1-8401-4709-8a7c-0053744c940b)

Keep pressing down until you get to the 'Return to Menu Tree?' option and press enter.

Once this is complete, using the arrow keys you will see the new GAMES menu item in the Menu Tree Editor, see example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/ab7b29ce-03f7-4071-b22e-ce273bec863e)

Next, with the GAMES menu item selected, press F2. Select Menu Page then leave the default options and put 'Games' in the Page Title.

Then, under Menu Select Options in position 1 press B and enter details as we did in the top menu, see example below.
![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/84c4e48d-2a8e-4378-85b2-37f8006f15be)

Save and return to the menu tree as done previously.  Finally, you will need to edit the newly created BATTLEDROIDS menu by selecting it (use the left and right arrow keys to navigate to sub-items) and pressing F2 again.  When prompted, select Module Page.  Leave the default options and when you get to Module Name, select BattleDroids from the drop-down list. Select 'Return to Menu Tree'. See example below.

![image](https://github.com/TheMajorBBS/MBBS-v10/assets/80726441/07cbe778-0c8c-4805-9bd2-9eae1f13b033)

Press F10 to exit the Menu Tree Editor.

Once you log into your BBS, you will see the newly created Games menu option and when you select it, you will see BattleDroids which you can now select and play.

## Connecting to MajorLink

If you wish to connect your BBS to MajorLink (our inter-BBS network, allowing users across MBBS systems to communicate in real time via Teleconference or via distributed forums), please follow these steps:

- Ensure your BBS is setup and configured correctly.  Pay particular note to ensuring the BBS Name, hostname and domain are set correctly.
- Run WGSDMOD.EXE from the BBS installation directory.  

You will see two lists, the one on the left lists modules that are currently enabled, and the one on the right lists disabled modules. See below example.

<img width="641" height="400" alt="image" src="https://github.com/user-attachments/assets/bf618f31-93f9-4705-840c-1de1407ebe2b" />

Use TAB to move between the two lists, highlight one of the MajorLink modules (Client, Messaging and Teleconference) and press enter.  The highlighted module will be moved to the other side.  **You must enable all three for MajorLink to work correctly**. Once complete, use ALT-X to exit.

**Note: DO NOT enable any of the pre-disabled (such as ActiveHTML, C/S, Worldwide Web, etc) as these have been removed in MBBS v10.  Doing so will cause your BBS to crash.**

# Troubleshooting

If after a BBS crash or not setting Administrator permissions you are unable to restart the BBS, it is likely because the Btrieve engine is still running.  Please manually close it using task manager (right click MDKE Workstation -> End task) and try to re-start the BBS. See below example:


![MKDE](https://github.com/user-attachments/assets/2b01d8f9-d751-4e9f-974c-fb41021a24f4)
