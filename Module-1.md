# Git

By far, the most widely used modern version control system in the world today is Git. Git is a mature, actively maintained open-source project originally developed in 2005 by Linus Torvalds, the famous creator of the Linux operating system kernel. A staggering number of software projects rely on Git for version control, including commercial projects as well as open source. Developers who have worked with Git are well represented in the pool of available software development talent and it works well on a wide range of operating systems and IDEs (Integrated Development Environments).

# Git Config


Git comes with a tool called git config that lets you get and set configuration variables that control all aspects of how Git looks and operates.

* How to change the default branch name?  
```
  $ git config --global init.defaultBranch main
```

* Checking your setting:-
```
$ git config --list 
```

* How to get help for a specific command:
```
$ git command_name -h
eg git add -h
   git commit -h. 
```
The git config command can accept arguments with different levels to operate on. The following configuration levels are available:

* --local: By default, git config will write to a local level if no configuration option is written. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config

* --global: Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. ~ /.gitconfig on Unix systems and C:\Users\.gitconfig on windows

* --system: System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos. The system-level configuration file lives in a gitconfig file off the system root path. On Windows, this file can be found at C:\Documents and Settings\All Users\Application Data\Git\config.


# Repositories


## What is a repository?

* A repository is a central location where data is stored and managed.
* In the context of software development, a repository typically refers to a version control system (VCS) that stores source code, configuration files, and other related assets.

**Here are some key points about repositories:**

* Version control: A repository allows developers to track changes to code and collaborate with others by storing different versions of files and enabling version control.

* Access control: Repositories can be configured with various access controls to limit who can view, edit, or merge code changes. This helps ensure that only authorized individuals can access or make changes to the codebase.

* Collaboration: Developers can use repositories to work collaboratively on a project, making it easier to track changes, merge code changes, and coordinate work.

* Branching and merging: Repositories enable developers to create separate branches of code, which can be worked on independently and merged back into the main branch when ready. This helps avoid conflicts between changes made by different developers.

* Hosting: Repositories can be hosted locally or remotely. Popular remote hosting services include GitHub, Bitbucket, and GitLab, which provide additional features such as code review, issue tracking, and continuous integration.

* How to get a git repository:
```
  1. You can take a local directory that is currently not under version control, and turn it into a Git repository, or
  2. You can clone an existing Git repository from elsewhere.
```
* How to make a local repository to a git repository:
```
$ git init
```
![image](https://user-images.githubusercontent.com/72941052/220019559-0978b01b-834b-443c-ae1d-e0a0896e8f78.png)

* How to track new files:
```
$ git add file_name 
```

## Short Status
```
$ git status -s
 M README
MM Rakefile
A  lib/git.rb
M  lib/simplegit.rb
?? LICENSE.txt
```
* M-> modified files
* MM-> The Rakefile was modified, staged and then modified again, so there are changes to it that are both staged and unstaged.
* A-> new files that have been added to the staging area
* ??-> not tracked 


# Diffing


```
$ git diff
Shows the content we added after the previous commit.
```

# Commit
* Adding commits keep track of our progress and changes as we work.
* Git considers each commit change point or "save point".
* It is a point in the project you can go back to if you find a bug, or want to make a change.
* When we commit, we should always include a clear message.

* Basic syntax for using commit is:
```
$ git commit -m "First Commit."
```

## Skipping the Staging Area:
Adding the -a option to the git commit command makes Git automatically stage every file that is already tracked before doing the commit, letting you skip the git add part.
```
$ git commit -a -m 'Add all changes.'
That’s because the -a flag includes all changed files. This is convenient, but be careful; sometimes this flag will cause you to include unwanted changes.
```
## Removing files:
To remove a file from Git, you have to remove it from your tracked files (more accurately, remove it from your staging area) and then commit. The git rm command does that, and also removes the file from your working directory so you don’t see it as an untracked file the next time around.
```
$ git rm file_name
```
# Stages of a File:

Whenever an operation is committed by the user, Git will look only for the files which are present in the working area, and not all the modified files. Only the files which are present in the working area are considered for commit operation. The user of the working tree gets to change the files by modifying existing files and removing or creating files. There are a few stages of a file in the working tree of a repository:
## Untracked Files:

Untracked basically means that Git sees a file you didn’t have in the previous snapshot (commit), and which hasn’t yet been staged.

## Unmodified Files:

The files that haven't changed since the last commit.

## Modified Files:

Means that you have changed the file but not committed it to the database yet.

## Staged:

Data is safely stored in the local database.


![image](https://user-images.githubusercontent.com/72941052/220020218-6f093765-3904-44de-b36b-b840a6a8b890.png)

## gitignore: 
* You can configure Git to ignore files you don't want to check into GitHub.
* You can create a .gitignore file in your repository's root directory to tell Git which files and directories to ignore when you make a commit.
* To share the ignore rules with other users who clone the repository, commit the .gitignore file into your repository.
**Command to create .gitignore file**
```
touch .gitignore
```
The rules for the patterns you can put in the .gitignore file are as follows:

* Blank lines or lines starting with # are ignored.
* Standard glob patterns work, and will be applied recursively throughout the entire working tree.
* You can start patterns with a forward slash (/) to avoid recursivity.
* You can end patterns with a forward slash (/) to specify a directory.
* You can negate a pattern by starting it with an exclamation point (!).

```
# ignore all .a files
*.a

# but do track lib.a, even though you're ignoring .a files above
!lib.a

# only ignore the TODO file in the current directory, not subdir/TODO
/TODO

# ignore all files in any directory named build
build/

# ignore doc/notes.txt, but not doc/server/arch.txt
doc/*.txt

# ignore all .pdf files in the doc/ directory and any of its subdirectories
doc/**/*.pdf
```

# Log Command:
After you have created several commits, or if you have cloned a repository with an existing commit history, you’ll probably want to look back to see what has happened. The most basic and powerful tool to do this is the git log command.
This command shows the result in descending order i.e. most recent commit will be at the top.
Commands used frequently:
`git log --oneline` `git log --pretty=oneline` `git log --stat` `git log --patch`

# Branching:
Independent line of development or abstraction to added, committed or staged project.
## Why do we need it??
1. New features could break code.
2. Collaboration process:
Allows to verify contribution and select which to add to the project.
* Their is a special pointer called HEAD which tells at which branch you are currently working.
  Some useful commands are:-
`git branch` `git branch <branch_name>` `git brach -m <new_branch_name>`.

## Checkout
This command is used to switch between branches.
* Crucial command: `git checkout <branch_name>`

# Reset
Resetting is a way to move the the current tip of a branch to a previous commit.Git reset is a simple way to undo changes that haven’t been shared with anyone else. This is because git reset changes the history of the repository and so should only be used when changes have not been made public, such as when pushed to a remote repository. Commands `git reset HEAD~1` `git reset -- hard HEAD~2` `git reset --soft HEAD~3`

# Revert
git revert is used to remove the commits from the remote repository. 
syntax: `git revert <commit id of the commit that needs to be removed>`

# Cherry Pick

* Is used if you want to apply particular commit from one branch into another branch.
* Mainly used if you don't want to merge the whole branch & want some of the commits of that branch.
* Syntax: First go to branch in which you want the commit then `git cherry-pick <hash of the commit you want>`
# Merge Conflict
Sometimes multiple developers try to edit the same content then a merge conflict arises. 
* Types of merge conflicts : 
(i) Git fails to start the merge 
(ii) Git fails during the merge

# Stashing 
This command allows you to switch branches without committing the changes in the current branch.
Commands are as follows: `git stash` `git stash apply` `git stash clear`.

# Remote
Remote repositories are versions of your project that are hosted on the Internet or network somewhere. You can have several of them, each of which generally is either read-only or read/write for you.
* This command authorizes you to create, view, and delete connections to other repositories present in the system.
* Some crucial commands are as follows: `git remote` `git remote -v` `git remote add <name_file> <url>`
`git remote rename <old-name> <new-name>`

## Git Rebase
* Rebasing is the process of moving or combining a sequence of commits to a new base commit. Rebasing is most useful and easily visualized in the context of a feature branching workflow.
* The primary reason for rebasing is to maintain a linear project history.
* For example, consider a situation where the main branch has progressed since you started working on a feature branch. You want to get the latest updates to the main branch in your feature branch, but you want to keep your branch's history clean so it appears as if you've been working off the latest main branch. This gives the later benefit of a clean merge of your feature branch back into the main branch. Why do we want to maintain a "clean history"? The benefits of having a clean history become tangible when performing Git operations to investigate the introduction of a regression
*  One should never rebase commits once they've been pushed to a public repository. The rebase would replace the old commits with new ones and it would look like that part of your project history abruptly vanished.
* Crucial Commands: `git rebase <base>` `git rebase --interactive <base>`

# Push & Pull
* The git pull command is a combination of git fetch which fetches the recent commits in the local repository and git merge, which will merge the branch from a remote to a local branch also 'remote_name' is the repository name and 'branch_name' is the name of the specific branch. 
* The git push command is used to transfer or push the commit, which is made on a local branch in your computer to a remote repository like GitHub.
* Crucial commands are as follows: `git push 'remote_name' 'branch_name'` `git pull 'remote_name' 'branch_name'` 

# Gitlab
* GitLab is open-source for community edition.
* GitLab provides the feature of navigation into the repository.
* It is a cloud-native application and is highly secure.
* GitLab is available with many bugs and it makes the user experience sloppy.
* It is owned by GitLab Inc.
* More secure than Github.

# Github
* GitHub is not open source.
* GitHub allows users to navigate usability.
* It is used for sharing the work in front of the public.
* There is a limited private repository.
* It is owned by Microsoft Corporation.
* It is less secure as security Dashboard, License Compliance is missing in GitHub.

# Merge Request
A merge request is simply a request from a user to merge their code from one branch to another, typically to the master branch. Git merge requests (MR) are the foundation of the GitLab version control platform. They are called merge requests because their final action is merging the branch with the main feature branch.

# Pull Request 
Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

# Merge Request vs Pull Request
* Their difference lies in which site they are used; GitHub uses the Git pull request, and GitLab uses the Git merge request.
*  Consider both of them the web-based version of saying to a project team, "Hey guys, I've been working on this cool thing, and I want to add it to our collective work. Is everyone cool with this? If not, can you suggest any edits or tweaks? Otherwise, I plan to add my work now."
* Remember that, in both cases, there’s a difference between the request and the command. For example, users initiate a pull request because they want to execute a Git pull command, and users submit a merge request when they want to run Git merge.

# Forking
Forking creates your own copy of a repository in a remote location (for example, GitHub). Your own copy means that you will be able to contribute changes to your copy of the repository without affecting the original repository.
![image](https://user-images.githubusercontent.com/72941052/213363333-48ee9f5e-b2a5-44fd-829e-afa87a657594.png)
## When should I fork a repository?
You will want to fork a repository if you would like to integrate changes to an existing open-source repository.
In this case, you would create a fork, work on the changes you want to implement, then create a pull request to merge the changes you’ve made from your fork into the original repository.
Forks create a safe environment for the original repository – no matter how much experimentation you do in your own fork, the original repository is not affected at all.




































 







