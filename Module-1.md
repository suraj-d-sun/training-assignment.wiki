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

Git branches are effectively a pointer to a snapshot of your changes. Instead of copying files from directory to directory, Git stores a branch as a reference to a commit. In this sense, a branch represents the tip of a series of commits—it's not a container for commits. 


The `git branch` command lets you create, list, rename, and delete branches. It doesn’t let you switch between branches or put a forked history back together again. For this reason, `git branch` is tightly integrated with the `git checkout` and `git merge` commands.


* `$ git branch` List all of the branches in your repository.
* `$ git branch <branch>` Create a new branch called ＜branch＞. This does not check out the new branch.
* `$ git branch -d <branch>` Delete the specified branch. This is a safe operation in that Git prevents you from deleting the branch if it has unmerged changes.
* `$ git branch -m <branch>` Rename the current branch to ＜branch＞.
* `$ git branch -a` List all remote branches. 


***
## Log command

Git log is a utility tool to review and read a history of everything that happens to a repository. Multiple options can be used with a git log to make history more specific. A git log contains the following data:

1. * A commit hash, which is a 40 character checksum data generated by SHA. It is a unique number.
1. * Commit Author metadata: The information of authors such as author name and email.
1. * Commit Date metadata: It's a date timestamp for the time of the commit.
1. * Commit title/message: It is the overview of the commit given in the commit message.

* `$ git log` The basic git log command will display the most recent commits and the status of the head.
* `$ git log --oneline` It is used to display the output as one commit per line. It also shows the output in brief like the first seven characters of the commit SHA and the commit message.
* `$ git log --stat` The log command displays the files that have been modified. It also shows the number of lines and a summary line of the total records that have been updated.
* `$ git log --patch` The git log patch command displays the files that have been modified.
* `$ git log --after="yy-mm-dd"' The above command will display all the commits made after the given date.
* `$ git log --author="Author name"` The above command will display all the commits made by the given author.


***
## Reset and Revert

Resetting is a way to move the the current tip of a branch to a previous commit. Git reset is a simple way to undo changes that haven’t been shared with anyone else. This is because git reset changes the history of the repository and so should only be used when changes have not been made public, such as when pushed to a remote repository. Commands `git reset HEAD~1` `git reset -- hard HEAD~2` `git reset --soft HEAD~3`. At a surface level, git reset is similar in behavior to git checkout. Where git checkout solely operates on the HEAD ref pointer, git reset will move the HEAD ref pointer and the current branch ref pointer.


The git revert command can be considered an 'undo' type command, however, it is not a traditional undo operation. Instead of removing the commit from the project history, it figures out how to invert the changes introduced by the commit and appends a new commit with the resulting inverse content. 

* git revert is used to remove the commits from the remote repository. syntax: `git revert <commit id of the commit that needs to be removed>`

***
## Cherry Pick

* Is used if you want to apply particular commit from one branch into another branch.
* Mainly used if you don't want to merge the whole branch & want some of the commits of that branch.
* Syntax: First go to branch in which you want the commit then `git cherry-pick <hash of the commit you want>`
***

## Merge conflicts

Merging and conflicts are a common part of the Git experience. Conflicts generally arise when two people have changed the same lines in a file, or if one developer deleted a file while another developer was modifying it.

Types of merge conflicts

* Git fails to start the merge : A merge will fail to start when Git sees there are changes in either the working directory or staging area of the current project. Git fails to start the merge because these pending changes could be written over by the commits that are being merged in. The local state will need to be stabilized using `git stash`, `git checkout`, `git commit` or `git reset`.


* Git fails during the merge : A failure DURING a merge indicates a conflict between the current local branch and the branch being merged. This indicates a conflict with another developers code. Git will do its best to merge the files but will leave things for you to resolve manually in the conflicted files. 


***
## Stashing

This command allows you to switch branches without committing the changes in the current branch. git stash temporarily shelves (or stashes) changes you've made to your working copy so you can work on something else, and then come back and re-apply them later on. Commands are as follows: `git stash` `git stash apply` `git stash clear`.
***
## Remote

Remote repositories are versions of your project that are hosted on the Internet or network somewhere. You can have several of them, each of which generally is either read-only or read/write for you.

* This command authorizes you to create, view, and delete connections to other repositories present in the system.
* Some crucial commands are as follows: `git remote` `git remote -v` `git remote add <name_file> <url>` `git remote rename <old-name> <new-name>`
***
## Pull & Push

* The git pull command is a combination of git fetch which fetches the recent commits in the local repository and git merge, which will merge the branch from a remote to a local branch also 'remote_name' is the repository name and 'branch_name' is the name of the specific branch.
* The git push command is used to transfer or push the commit, which is made on a local branch in your computer to a remote repository like GitHub.
* Crucial commands are as follows: `git push 'remote_name' 'branch_name'` `git pull 'remote_name' 'branch_name'`
***
## GitHub & GitLab

GitLab : GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process. It provides a variety of management by which we can streamline our collaborative workflow for completing the software development lifecycle. It also allows us to import the repository from Google Code, Bitbucket, etc. 


Following are some features of GitLab: 

* Open-source community edition repository management platform.
* Easy Maintaining of a repository on a server.
* Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.
* More Spontaneous User interface and authentication features.
* User Permission and Branch protection are enhanced.


GitHub: GitHub is a repository hosting service tool that features collaboration and access control. It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository. 
Following are some features of GitHub: 


Specifies milestones and labels to the projects.
* Comparison view between branches is allowed.
* GitHub Pages allows us to publish and host websites within GitHub.
* Syntax highlight feature.
* It allows third-party API integrations for bug tracking and cloud hosting.

***
## Merge Request

A merge request is simply a request from a user to merge their code from one branch to another, typically to the master branch. Git merge requests (MR) are the foundation of the GitLab version control platform. They are called merge requests because their final action is merging the branch with the main feature branch.

***
## Pull Request

Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

***

## Merge vs Pull

* Their difference lies in which site they are used; GitHub uses the Git pull request, and GitLab uses the Git merge request.
* Consider both of them the web-based version of saying to a project team, "Hey guys, I've been working on this cool thing, and I want to add it to our collective work. Is everyone cool with this? If not, can you suggest any edits or tweaks? Otherwise, I plan to add my work now."
* Remember that, in both cases, there’s a difference between the request and the command. For example, users initiate a pull request because they want to execute a Git pull command, and users submit a merge request when they want to run Git merge.

## Forking

A fork is a rough copy of a repository. Forking a repository allows you to freely test and debug with changes without affecting the original project. One of the excessive use of forking is to propose changes for bug fixing. To resolve an issue for a bug that you found, you can:


* Fork the repository.
* Make the fix.
* Forward a pull request to the project owner.

The forking and branching are excellent ways to contribute to an open-source project. These two features of Git allows the enhanced collaboration on the projects. Forking is a safe way to contribute. It allows us to make a rough copy of the project. We can freely experiment on the project. After the final version of the project, we can create a pull request for merging. It is a straight-forward process.