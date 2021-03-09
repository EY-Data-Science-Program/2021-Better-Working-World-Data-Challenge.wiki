# Introduction

This page describes the use of Git for this challenge and how it can help
individuals and, in particular, teams coordinate and share their solutions and
work.

If you are participating in this challenge with other individuals, or your
making use of multiple environments (e.g. some work on your local computer,
some in an Azure environment), you almost certainly want to use version control
to synchronise between people and platforms.


# What is Version Control?

When working with code, it is often a good idea to use some form of Source Code
Management (SCM, also referred to as version control). SCM tools are used to
track what was changed, when it was changed, why (as long as the author
provides a reason!) and by whom.

These capabilities are most useful when multiple people are collaborating on
the same code project. They allow teams to safely work on the same files, to
share and merge their code, compare versions, rollback to old versions, manage backups, manage
concurrent branches of work and lots more.


# Learning Git

So you're likely reading this wiki on GitHub. GitHub is a hosting service for
Git repositories. Git is one of various version control systems, generally the
most popular. A repository is basically a folder of files that is being
tracked.

There are plenty resources to learn the basics of using Git, some good ones are
listed below.

- [The Git Book](https://git-scm.com/book/en/v2): Official book on git. Chapter one provides a detailed history and rationale plus installation instructions, Chapter two covers the basics.
- [The Git Handbook]( https://guides.github.com/introduction/git-handbook/ ) by Github. This covers basic Git commands and explains how GitHub fits into the picture.
- [What is Git?]( https://www.atlassian.com/git/tutorials/what-is-git): a Git tutorial by Atlassian. Atlassian also provide a [cheat sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet) which can prove invaluable for Git users at any level.
- [Visualising Git]( http://git-school.github.io/visualizing-git/ ) again by GitHub. This is an excellent resource to help you get your HEAD around all concepts in git, especially branching and merging. Try all the basic commands in its interactive terminal and watch the Git tree grow!


# EY Data Science Challenge Quickstart

###  _**Creating a Repository in GitHub**_

•	Login to GitHub with your username and password. If you don’t have one, please sign up. After logging on, create a new repository in GitHub by clicking on ‘New’ button as highlighted in the picture below.

![image](https://user-images.githubusercontent.com/79289948/109950288-7765e200-7d30-11eb-9872-7dd3ddb2879d.png)

•	A new page appears. Type in a repository name and description. Remember to make the repository private so that only your teammates have access to your code. Finally click on ‘Create Repository’ button at the bottom of the page.

![image](https://user-images.githubusercontent.com/79289948/109960193-9bc7bb80-7d3c-11eb-9477-0f036aee261d.png)

•	Inviting your teammates to collaborate: Navigate to the main page of the repository you have created. Under your repository name, click Settings. In the left sidebar, click Manage access. Click ‘Invite a collaborator’.

![image](https://user-images.githubusercontent.com/79289948/109960338-c285f200-7d3c-11eb-99db-902f992ccd18.png)

### _**Setup Git on your Virtual Machine**_

•	Launch Jupyter notebooks (in your VM) by entering the public domain IP in your browser.  Open a new Terminal windows by clicking on the ‘New’ button on the right and then selecting ‘Terminal’.

![image](https://user-images.githubusercontent.com/79289948/109960655-2ad4d380-7d3d-11eb-88d9-0a6291507f5e.png)

•	Once the terminal is open, setup your name & email in git by running following commands on terminal

![image](https://user-images.githubusercontent.com/79289948/109960746-4809a200-7d3d-11eb-9ada-c8e69de2a9d0.png)


•	Connect your git client with GitHub by caching your password. Running the following in the command line will store your credentials:

![image](https://user-images.githubusercontent.com/79289948/109960872-65d70700-7d3d-11eb-870a-e68678a770e4.png)



### _**Clone Repository**_

•	Let’s clone the GitHub repository on our VM by running following on the terminal. The below command will create TeamZ_Repository directory on our Virtual machine which is linked to username/ TeamZ_Repository on GitHub. It will also clone any files that may be inside the folder. This way you can also access your teammate's files.

![image](https://user-images.githubusercontent.com/79289948/109961056-974fd280-7d3d-11eb-916b-3c8fb33105dd.png)

When prompted, please enter your username and password for your GitHub account.

![image](https://user-images.githubusercontent.com/79289948/109961126-ad5d9300-7d3d-11eb-866c-da86f5bc3d5f.png)

Please note that the https link of the repository to be cloned is taken from GitHub by clicking on the green button ‘code’:

![image](https://user-images.githubusercontent.com/79289948/109961401-0cbba300-7d3e-11eb-8de4-60685c48da00.png)

•	After this step, you would be able to see TeamZ_Repository in your Virtual machine tree. This can be your working repository or folder where you put any codes you would like to manage via Github.

![image](https://user-images.githubusercontent.com/79289948/109961619-4e4c4e00-7d3e-11eb-9480-be28d6fce42b.png)


### _**Push Notebooks to GitHub**_

•	Our repository TeamZ_repository is empty initially. Let’s assume you create some code in a new notebook:  `TeamZ_repository/AnalysisCode1.ipynb` in the virtual Machine. You can push this notebook to Github by following commands: 

![image](https://user-images.githubusercontent.com/79289948/109961765-7b006580-7d3e-11eb-887a-be8739b28919.png)

This tells the VM git client to start tracking the file. `git status` command tells which files are being tracked as shown in picture below.

![image](https://user-images.githubusercontent.com/79289948/109961882-a71be680-7d3e-11eb-92db-7398c0e4a048.png)

You can see that AnalysisCode1.ipynb is under `Changes to be committed` so it’s being tracked by our git client (in this case it is on our Virtual Machine). 

•	Next use `git commit` to commit the changes using the below command. Commit simply creates a checkpoint (or version) that you can revert back to at any time. It is best practice to leave a comment describing the what the changes in this version are, and who made them (your name).

![image](https://user-images.githubusercontent.com/79289948/109962173-fc57f800-7d3e-11eb-802a-dc4ffaa2a0dd.png)

•	Now finally push this commit to GitHub using the command below. When prompted, please enter your github username and password.

![image](https://user-images.githubusercontent.com/79289948/109962516-640e4300-7d3f-11eb-8830-aa2985847af8.png)


Now your code is stored as a version in your team's Github repository. As you and your teammates work, if you wish to get the latest committed changes made by your teammates, follow the instructions above under "Clone Repository" again to refresh the files in your environment.





