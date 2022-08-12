Welcome to the DREditor wiki!

# DREditor Installation Guide

### Cloning DREditor as Package in your Unity Project
Before you can use DREditor, you need to add it as package.

There are two methods. **With git** and **Without git**. DREditor is being updated and developed using github as version control. If you have experience using git I strongly recommend you to clone the package using a git client. If you do not have any experience with git you can also download the package in a .zip file.
If you do not use git you cannot check for updates. If there is an update you’ll have to manually download the .zip again and replace the package in your project.

### Method 1: With Git.
1. Open your Unity Project or create a new one if you don’t have one yet using Unity 2019.1.1 or later.
2. Open your git client and clone “https://github.com/happy30/DREditor.git” directly into [Your unity project folder]/Packages/DREditor. 
Note: If your project is on git already consider adding it as a submodule instead.
3. Open Packages folder in explorer and find manifest.json. open this file with notepad.
4. You’ll see a list of packages. scroll down and add 
	"nl.happy30.drsimulator": "1.0.0"
and put a comma [,] at the end of the second to last package.

### Method 2: Without Git.
1. Open your Unity Project or create a new one if you don’t have one yet using Unity 2019.1.1 or later.
2. Follow this link: https://github.com/happy30/DREditor and make sure you are on the dev branch for the latest updates
3. navigate to the green “Clone or download” button. Click the button and click “Download ZIP”.
4. Open your Unity project in file explorer and unzip the folder in the zip in the Packages folder.
5. You’ll also find **manifest.json** in the Packages folder. open this file with notepad.
6. You’ll see a list of packages. scroll down and add 
	"nl.happy30.dreditor": "1.0.0"
and put a comma [,] at the end of the second to last package.
