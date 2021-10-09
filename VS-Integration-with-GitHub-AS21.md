This tutorial will demonstrate how project artifacts can be pushed to a GitHub repository directly from Visual Studio Code.

#### Contents

- [Pre-requisites - Visual Studio Code, Git, GitHub account](#pre-requisites---visual-studio-code-git-github-account)
- [1. Cloning a remote GitHub repository](#1-cloning-a-remote-gitHub-repository)
- [2. Committing changes to the remote repository](#2-committing-changes-to-the-remote-repository)
- [3. Synchronizing the repository](#3-synchronizing-the-repository)
- [4. Managing and collaborating changes to the repository](#4-managing-and-collaborating-changes-to-the-repository)
    - [a. View difference](#a-view-difference)
    - [b. Staging](#b-staging)
    - [c. Discard changes](#c-discard-changes)
    - [d. View changes by other team members](#d-view-changes-by-other-team-members)
    - [e. Resolve conflicts](#e-resolve-conflicts)
    - [f. View the history of changes](#f-View-the-history-of-changes)
- [5. Editing Wiki documentation locally](#5-editing-wiki-documentation-locally)
    - [a. Creating First Page](#a-creating-first-page)
    - [b. Cloning Wiki locally](#b-cloning-wiki-locally)
    - [c. Committing changes to Wiki](#c-committing-changes-to-wiki)
- [6. Adding images to Wiki documentation](#6-adding-images-to-wiki-documentation)
    - [a. Adding images to a local folder](#a-adding-images-to-a-local-folder)
    - [b. Referencing images in Wiki documentation](#b-referencing-images-in-wiki-documentation)
- [7. Using GitHub Dev](#7-Using-GitHub-Dev)

## Pre-requisites - Visual Studio Code, Git, GitHub account
Please install [Visual Studio Code](https://github.com/DigiBP/digibp.github.io/wiki/Installations-SS20) and register to [GitHub](https://github.com/join) before following this tutorial.

**Check if Git is already installed:**

Please verify if you already have Git installed by typing `git --version` in Terminal/Command Prompt. If not, please install [Git](https://github.com/DigiBP/digibp.github.io/wiki/Installations-SS20). 

**Windows:**
After you have installed [Git](https://github.com/DigiBP/digibp.github.io/wiki/Installations-SS20), it is important to configure your Github username and email address for commitments. In this way, Visual Code Studio will allow you to upload local repository changes to Github. <br>

Set global username/email:<br>
1. Open Git command line (Git Bash) <br>
    <img src="https://digibp.github.io/images/wiki/VS_Git/VS_Git_ComandLine.jpg" alt="" width="500"> <br>

2. Set user name:<br>
    Type the following command: <br>
    `git config --global user.name "YOUR_GITHUB_USERNAME"`<br>
    <img src="https://digibp.github.io/images/wiki/VS_Git/VS_Git_ComandLine_UserName.jpg" alt="" width="500"> <br>

3. Set user email:<br>
    Type the following command: <br>
    `git config --global user.email "YOUR_@EMAIL_ADDRESS"`
    <img src="https://digibp.github.io/images/wiki/VS_Git/VS_Git_ComandLine_UserEmail.jpg" alt="" width="500"> <br>

**MacOS:**
No additional configuration is needed on MacOS.

## 1. Cloning a remote GitHub repository
In order to work on your local machine, you need to clone an existing GitHub repository, specifically the team repository that will be used for the final DigiBP project.

Click on the View Menu and select Command Palette...
[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_View.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_View.png)

Type Git:Clone in the textbox that opens.
[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_Clone.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_Clone.png)

Copy the URL from the GitHub repository of your team.
[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_RepURL.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_RepURL.png)

Paste it in VS as shown below:
[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_CloneURL.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_CloneURL.png)

Select a local folder where the repository will be cloned. The local folder should be created in advance.
[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_LocalRep.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_LocalRep.png)

The folder structure of your repository will be displayed in VS.
[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_FolderStruct.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_FolderStruct.png)

## 2. Committing changes to the remote repository

Add a file to one of the folders, for example, the pizza_order.bpmn model to the resources folder. VS displays this file with an indicator "U" and a number 1 as shown in the image below, indicating that one file has been added/modified in the local repository.

[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_NewFile.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_NewFile.png)

Click on the Fork icon on the left to go to the Source Control View. Then click on the tick sign as highlighted in the image below.

[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_SourceControlView.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_SourceControlView.png)

Click Yes for staging the file and enter a commit message. The commit message should be a meaningful text that summarizes the change to the repository.

## 3. Synchronizing the repository
Click on synchronize changes icon at the bottom left and click OK for pushing the changes to GitHub repository - please refer to the image below.

If you are not logged in to GitHub, a notification to enter GitHub userid and password will appear.

**Step 2 and 3 are both required in order to successfully push a change to the GitHub repository.**

## 4. Managing and collaborating changes to the repository

The team members can pull changes from the repository by synchronizing as described above.

[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_Diff_Staging.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_Diff_Staging.png)

### a. View Difference
In the Source Control view, if clicked on the changed file, you can see the difference as compared to the version in the GitHub repository.

### b. Staging
Staging enables committing selected files. Unstaged files do not get committed to GitHub and can be continued to edit. To stage a file, click on the '+' icon next to the file. Refer to the image above.

### c. Discard changes
In cases of conflict, the changes to the local file can be discarded by clicking on the discard icon as shown in the image above.

### d. View changes by other team members
The changes made by other team members can be pulled by synchronizing the repository. To view the history of changes, an additional extension 'GitHub History' ([see instructions](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)) needs to be installed.

### e. Resolve Conflicts
While working in collaboration, a very likely scenario is to face conflicts while modifying the same file. If multiple members commit changes to the same file, Git identifies it as a conflict. Visual Studio code provides the possibility of resolving conflicts by either accepting current (local) changes, accepting the incoming changes (by other members) or accept both changes (if the changes are not interfering with each other). The following image illustrates this behavior:

[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_Conflict.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_Conflict.png)

### f. View the history of changes
To view the history of all the changes performed on a particular file and the corresponding author, one needs to install an additional plugin. Plugins can be installed by visiting the Extensions tab in Visual Studio Code, see the icon in the below image:

[![](https://digibp.github.io/images/wiki/VS_Git/VS_Extensions.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Extensions.png)

Search for "git history" and you will see several extensions, please click on Install button to install the extension that you want. Here we use the extension **GitLens**. As soon as the extension is installed, you will see some additional features that will allow you to view the history of changes to a file, as shown in the below image:

[![](https://digibp.github.io/images/wiki/VS_Git/VS_Git_History.png)](https://digibp.github.io/images/wiki/VS_Git/VS_Git_History.png)

# 5. Editing Wiki documentation locally

The wiki documentation can be created and edited locally from your computer using VS Code.

### a. Creating First Page
The first page of your Wiki documentation should be created directly in your Github repository by clicking on the Wiki link and then on the "Create the first page" and then "Save". 

[![](https://digibp.github.io/images/wiki/VS_Git/Create_First_Wiki_Page.PNG)](https://digibp.github.io/images/wiki/VS_Git/Create_First_Wiki_Page.PNG)

As soon as the first page is created, you will notice a Github link that can be cloned (Clone this wiki locally).

[![](https://digibp.github.io/images/wiki/VS_Git/Clone_Wiki_Link.PNG)](https://digibp.github.io/images/wiki/VS_Git/Clone_Wiki_Link.PNG)

### b. Cloning Wiki locally
Next, you can simply copy the link to the Wiki and clone it using VS code by following the similar steps as above. Alternatively, you can use a tool like Github Desktop and use it to clone the Wiki repository.

[![](https://digibp.github.io/images/wiki/VS_Git/Clone_Wiki.PNG)](https://digibp.github.io/images/wiki/VS_Git/Clone_Wiki.PNG)

### c. Committing changes to Wiki
Once you have cloned the Wiki locally, you can start adding/editing the markdown pages (*.md). The wiki pages can be committed and pushed to Github by following steps similar to Step 2 and 3 above.

# 6. Adding images to Wiki documentation
Quite often you might want to include images in your wiki documentation. You can follow the two step approach given below for this purpose.

### a. Adding images to a local folder
Create a new folder <image_folder_name> in your main repository (not the Wiki repository) and add your images in this folder. You can create a structure by adding further folders inside this <image_folder_name>.

[![](https://digibp.github.io/images/wiki/VS_Git/Image_Folder.PNG)](https://digibp.github.io/images/wiki/VS_Git/Image_Folder.PNG)


### b. Referencing images in Wiki documentation
You can include the images in your Wiki documentation by using one of the following coding styles

```HTML
<img src="https://raw.githubusercontent.com/DigiBP/<your_repository_name>/master/<image_folder_name>/<image_name>" alt="" width="500">
```
or

```HTML
[![](https://<your_repository_name>/images/<image_folder_name>/Image_Folder.PNG)](https://raw.githubusercontent.com/DigiBP/<your_repository_name>/master/<image_folder_name>/<image_name>)
```
# 7. Using GitHub Dev
Most of the above mentioned actions can be performed using GitHub Dev directly in your browser. 

* Login to your GitHub account
* Open the repository you want to work with
* Press the "." key and open the VS code environment in your browser
* You can directly edit, preview and commit your files from here
* To compile, run or debug the source code, you will need a desktop application

You can find more features related to GitHub Dev here - https://dev.to/lostintangent/10-awesome-things-you-can-do-with-github-dev-5fm7