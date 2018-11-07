## Introduction
note: I assume we all have GIT installed and working on our devices. If this is not the case, just download Git from [here](https://git-scm.com/downloads) and install it, it should be super simple.

In this quick guide to working with git, we will go over the basics of working with git repositories. We will not discuss the theory behind git, and it's implementation, but rather the way we work with git on our day-to-day routine.
We will be presenting the most basic git commands and explaining how to use them. For the full list of git commands, visit the [git documentation](https://git-scm.com/docs) section on the git website. You will find deeper explanations and many examples there.

## Git vs. GitHub
**Git** is a revision control system, a tool to manage your source code history. \
**GitHub** is a hosting service for Git repositories. \
So they are not the same thing: **Git** is the **tool**, while **GitHub** is the **service** for projects that use Git.

## Running Git
on **Windows**, to run git simply navigate to your project directory with the window explorer, right click in it (not on any file, just in a blank white space) and choose `Git Bash Here`. It will open a colored command line for you to use.\
on **Linux** or **MacOS**, simply run the terminal in your project directory and start typing git commands.

## Creating a git repository
There are two ways to create a git repository:
1. `git init`: create a new, empty git repository
2. `git clone {url}`: import an existing git repository from a server.

In our case, method two is what we want, as the project already exists and we want to get a local copy of it on our machine.\
The {url} is to be found in the **Code** tab, under **download or clone** option.

## Branches
A git branch is a (lightweight) pointer to a commit. Simply put, it means you code can change in more than one direction simultaneously, create something that looks like a tree with branches, where each branch is a version of a code that started out as a different version and evolved. More on that in [this chapter](https://git-scm.com/book/en/v1/Git-Branching-What-a-Branch-Is) of the git documentation.

We have two types of branches:
1. **Local branches** - this is the code that is on our machine. Changes on this type of branch do not affect the code on the server, which means your changes are not backed-up and that other team members do not see this code.
2. **Remote branches** - this is the code that is on the remote server. Everyone can see it, clone it, etc.

We create local branches that we work on locally, and the push them to the server for the whole team to see, creating a remote branch off of our local branch. More on how we do it, later on.


### Create a branch
We create a branch by typing the following command:\
`git branch {branch-name}`\
where {branch-name} is the name of the new branch we want to create

note: make sure you branch only after getting the father branch's latest version of the code (using `git pull`, more on that later on).

### Changed active branch
We change the branch we are currently working on by typing the following command:\
`git checkout {branch-name}`\
where {branch-name} is the name of the branch we want to make active

### Hack: Creating a branch and making it active with our command
to do this, type the following command:\
`git checkout -b {branch-name}`\
where {branch-name} is the name of the new branch we want to create




## Pulling code from the server
A pull is basically a merge between the remote branch on the server and your local branch (more on `git merge` later on).
Before making any change to the project (like branching or committing), we need to make sure we have the latest version of the code (of the branch we are working on, more on branches later on).

To get the latest version of the code, run the following command:\
`git pull`

### Pulling after changes have been made
There are two possible scenarios in which you would want to pull after making changes:
1. **Committed changes** - you worked on your feature, and committed the changes. Now you want to pull the latest version of that branch from the server. If there are no conflicts, the pull will succeed and all is good. If there are conflicts however, you will need to resolve them (more on conflict resolution later on)
2. **Uncommitted changes** - you worked on your feature, changed some files, but haven't made a change you want to commit to the project. Maybe you were just testing different approaches, or just exploring the code. Now you want to really start developing, so you want to get the latest version of the code (before you branch, for example). Now, when you try to pull you get an error regarding uncommitted changes.\
to resolve this issue, run the following command: `git stash`. This command is out of scope for this guide, sorry.



## Commits
A git commit is a snapshot of the code your are working on. I will not got into further details, but it is highly recommended to read [this chapter](https://git-scm.com/book/en/v1/Git-Basics-Recording-Changes-to-the-Repository) of the git documentation.

### Track files
Before you can commit your changes, you need to tell git which files you have changed and would like to be saved in the snapshot. In order to do that, you run the following command:\
`git add {file-name}`\
where {file-name} is the full path to the file you want to commit later on.

If you want to track all the files and commit all files that have been changed, run the following command:\
`git add .`

### Commit your changes
After specifying which files should be included in the commit by adding them to the staging area (`git add ...`), you can now make the actual commit by running the following command:\
`git commit -m "{commit-message}"`\
where {commit-message} is the description of what has been changed in this commit.

Examples of bad commit messages: 
- "Changed file.txt" - can be seen in the commit, adds no information
- "Added a for loop in line 23" - too specific, and code oriented. State the purpose, not the changes.

Examples of good commit messages:
- "Added multi-line support in editor"
- "Fixed aliasing in control panel images"
- "Changed Import module to implement ModuleInterface"

### Syncing with the remote branch
All the commit made in the above manner are relevant only to you local branch. That is to say, no changed have been made to the remote branch, the server. To do that, run the following command:\
`git push`

The first push of a newly created branch will result in the following message:\
`fatal: The current branch {branch-name} has no upstream branch.`\
`To push the current branch and set the remote as upstream, use`\
`git push --set-upstream origin {branch-name}`\
where {branch-name} is the name of the new branch we created

To resolve this issue, simply run the suggested command once. It will link the local and remote branches, so every push you make from that (local) branch, will be synced with the appropriate remote branch on the server. From that moment on, just run `git push` when you want to sync that branch.


## Merging Branches & Conflict Resolution
For now, manually merging branches is out of scope for this guide. If you want to merge a branch into another one (for example, a feature branch into a master branch), navigate to the project site on GitHub, and submit a pull request.

