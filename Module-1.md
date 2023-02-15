# GIT & GITHUB:
The first thing you should do when you install Git is to set your user name and email address.
### How to setup username & email
* `git config --global user.name "YOUR_NAME"`
* `git config --global user.email "YOUR_EMAIL_ID"`
### How to see your username and email
* `git config --global user.name`
* `git config --global user.email`

***

## Configuration - Git config

### _`git config levels`_
The git config command is a convenience function that is used to set Git configuration values on a global or local project level. We'll be covering common configuration settings like email, username, and editor. The git config accepts arguments to specify on which configuration level to operate. When looking for a configuration value, Git prioritizes the following order of configuration levels.
* `1. local` When no configuration option is passed git config writes to a local level, by default.The repository of the .git directory has a file that stores local configuration values.
* `2. global` The application of the global level configuration includes the operating system user. Global configuration values can be found in a file placed in a user's home directory.
* `3. system` The System-level configuration includes all users on an operating system and all repositories. System-level configuration file is located in a git config file of the system root path.



### _`git config editor - core.editor`_

Many Git commands will launch a text editor to prompt for further input. One of the most common use cases for git config is configuring which editor Git should use. Listed below is a table of popular editors and matching git config commands :

1. atom `git config --global core.editor "atom --wait"`
1. emacs `git config --global core.editor "emacs"`
1. nano `git config --global core.editor "nano -w"`
1. vim `git config --global core.editor "vim"`
1. mac `git config --global core.editor "subl -n -w"`


***

## Repository

* #### _What is a Git repository?_

A Git repository is a virtual storage of your project. It allows you to save versions of your code, which you can access when needed.

* #### _Initializing a new repository: git init_

To create a new repo, you'll use the `git init` command. git init is a one-time command you use during the initial setup of a new repo. This will also create a new main branch. Pointing git init to an existing project directory will execute the same initialization setup as mentioned above, but scoped to that project directory.


* #### _Cloning an existing repository: git clone_

If a project has already been set up in a central repository, the clone command is the most common way for users to obtain a local development clone.
git clone is used to create a copy or clone of remote repositories. You pass git clone a repository URL.

`git clone <repo url>`

### Short Status

` $ git status -s `

New files that aren’t tracked have a ?? next to them, new files that have been added to the staging area have an A, modified files have an M and so on. There are two columns to the output — the left-hand column indicates the status of the staging area and the right-hand column indicates the status of the working tree. So for example in that output, the README file is modified in the working directory but not yet staged, while the lib/simplegit.rb file is modified and staged. The Rakefile was modified, staged and then modified again, so there are changes to it that are both staged and unstaged.


***



## Commit

The git commit command captures a snapshot of the project's currently staged changes. Committed snapshots can be thought of as “safe” versions of a project.


` $ git commit `
Commit the staged snapshot. This will launch a text editor prompting you for a commit message. After you’ve entered a message, save the file and close the editor to create the actual commit.

`$ git commit -a `
Commit a snapshot of all changes in the working directory. This only includes modifications to tracked files (those that have been added with git add at some point in their history).

`$ git commit -m "commit message" `
A shortcut command that immediately creates a commit with a passed commit message. By default, git commit will open up the locally configured text editor, and prompt for a commit message to be entered. Passing the -m option will forgo the text editor prompt in-favor of an inline message.

`$ git commit --amend `
This option adds another level of functionality to the commit command. Passing this option will modify the last commit. Instead of creating a new commit, staged changes will be added to the previous commit.


***

## Stages of a file
* ### Untracked 

Untracked basically means that Git sees a file you didn’t have in the previous snapshot (commit), and which hasn’t yet been staged.


* ### Staged 

Data is safely stored in the local database.

* ### Unmodified

The files that haven't changed since the last commit. 


* ### Modified

Means that you have changed the file but not committed it to the database yet.


***


## .gitignore

A gitignore file specifies intentionally untracked files that Git should ignore. Files already tracked by Git are not affected. The purpose of gitignore files is to ensure that certain files not tracked by Git remain untracked. 

To stop tracking a file that is currently tracked, use `$ git rm --cached`.


***


## Diffing

`$ git diff`

Shows the content we added after the previous commit.
***


## Branching
***
## Log command
***
## Reset and Revert
***
## Cherry Pick
***
## Merge conflicts
***
## Stashing
***
## Remote
***
## Pull & Push
***
## GitHub & GitLab
***
## Merge Request
***
## Pull Request
***
## Forking