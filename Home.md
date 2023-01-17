# Github:

# git Config

* Git config: 
```
Git comes with a tool called git config that lets you get and set configuration variables that control all aspects of how Git looks and operates.
```

* How to change default branch name?  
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

# Repositories

* What is a repository?
```
A place that hosts an application's code source, together with various metadata.
```

* How to get a git repository:
```
  1. You can take a local directory that is currently not under version control, and turn it into a Git repository, or
  2. You can clone an existing Git repository from elsewhere.
```
* How to make a local repository to git repository:
```
$ git init
```

* how to track new files:
```
$ git add file_name 
```

## Short Status
```
$ git status -s 
New files that aren’t tracked have a ?? next to them, new files that have been added to the staging area have an A, modified files have an M and so on. There are two columns to the output — the left-hand column indicates the status of the staging area and the right-hand column indicates the status of the working tree. So for example in that output, the README file is modified in the working directory but not yet staged, while the lib/simplegit.rb file is modified and staged. The Rakefile was modified, staged and then modified again, so there are changes to it that are both staged and unstaged.
```

## Viewing Your Staged and Unstaged Changes
```
$ git diff
Shows the content we added after the precious commit.
```
# Commit
* Basic syntax for using commit is:
```
$ git commit -m "First Commit."
```

## Skipping the Staging Area:
```
$ git commit -a -m 'Add all changes.'
That’s because the -a flag includes all changed files. This is convenient, but be careful; sometimes this flag will cause you to include unwanted changes.
```
## Removing files:
```
$ git rm file_name
```
# Stages of a File:

## Untracked Files:
```
Untracked basically means that Git sees a file you didn’t have in the previous snapshot (commit), and which hasn’t yet been staged.
```
## Unmodified Files:
```
The files that haven't changed since the last commit.
```
## Modified Files:
```
Means that you have changed the file but not committed it to the database yet.
```
## Staged:
```
Data is safely stored in the local database.
```






 







