# Git & Github


## Configuration - Git config
Git configuration allows users to customize and configure their Git environment. The Git configuration file is located in the user's home directory (~/.gitconfig). The git config command can be used to view and modify Git configuration settings.

The configuration settings are organized into three levels: `system`, `global`, and `local`.

### **1. System-level Configuration**
**System-level** configuration applies to all users on a particular machine and is stored in the `/etc/gitconfig` file. It can be edited using the `--system `option when running git config. These settings apply to all repositories on the machine and take precedence over global and local settings.

### **2. Global Configuration**
**Global** configuration applies to a specific user and is stored in the `~/.gitconfig `file. It can be edited using the `--global` option when running git config. These settings apply to all repositories for a particular user and take precedence over local settings.

### **3. Local Configuration**
**Local** configuration applies to a specific repository and is stored in the `.git/config `file within the repository. It can be edited using the `--local `option when running git config. These settings apply only to the repository in which they are set.

Example commands:
```git
git config --global user.name "Apurva Shukla" - set the username globally 

git config --global user.email "apurvashukla15@gmaill.com" - set the email globally> 
```

<img width="600" alt="git config" src="https://user-images.githubusercontent.com/57245377/221580780-554274b5-4e1d-41cf-b536-a08b2d9e9e11.png">

### **Editing the git config file in editor**

You can also edit the Git configuration file (gitconfig) directly in your favorite text editor. Here's how:

1. Locate the Git configuration file. Depending on your operating system, the file may be located in different directories. Use the following command to locate the file:

```
git config --list --show-origin
```
This will display a list of all Git configuration settings and their respective files. Look for the file path that ends with `.gitconfig `or `.config/git/config.`

2. Open the Git configuration file in your text editor. For example, to open the global Git configuration file in Vim, use the following command:

```
vim ~/.gitconfig
```
3. Edit the configuration values as needed. The file format is a simple INI-style format with sections and keys. For example:
```
[user]
    name = John Doe
    email = johndoe@example.com
```
4. Save the file and exit the text editor.

### Git Config Commands:
There are several git config commands that allow you to view, set, and remove configuration settings. Here are some of the most commonly used commands:

`git config --list`: This command lists all the configuration settings for the current repository.

`git config --global user.name "Your Name"`: This command sets the global user name for Git.

`git config --global user.email "youremail@example.com"`: This command sets the global user email for Git.

`git config --global core.editor "nano"`: This command sets the default text editor for Git.

`git config --unset <key>`: This command removes a specific configuration setting.

`git config --unset-all`: This command removes all configuration settings for a repository.

`git config --edit`: This command opens the Git configuration file in your default text editor, allowing you to edit it directly.


## Repository
In Git, a repository is a collection of files and folders that make up a project, along with the complete history of changes made to those files. It's a central place where developers can store, manage, and collaborate on the source code of a project.

**Types of Repositories**
There are two types of Git repositories:

* **Local Repository**: A local repository is stored on your computer, typically within a specific project directory. It contains all the files and folders that make up your project, along with the complete history of changes made to those files. You can use Git commands to manage and make changes to the local repository.

* **Remote Repository**: A remote repository is stored on a remote server, such as GitHub, GitLab, or Bitbucket. It's a central repository that allows developers to collaborate on a project by pushing and pulling changes to and from the remote repository. A remote repository can be created using Git hosting services, and you can use Git commands to `clone`, `push`, and `pull` changes to and from the remote repository.




Commonly used Git commands related to repositories:

* git init: Initializes a new Git repository in the current directory.
```
git init
```

<img width="600" alt="git_init" src="https://user-images.githubusercontent.com/57245377/221580898-c324de4f-18bd-4e35-ad33-37ab39ec89c6.png">

* git clone <repository-url>: Clones an existing Git repository from the specified URL.

```
git clone <remote_repository_url>
```

* git remote add <remote-name> <remote-url>: Adds a new remote repository to your local repository, identified by the specified remote name.




## Commit
A commit is a snapshot of changes made to a Git repository. A commit can be thought of as a record of changes made to the repository at a specific point in time. To commit changes in Git, use the git commit command.


1.**Creating a Commit:**
To create a commit, you first need to make changes to one or more files in the repository. Once you've made your changes, you can add them to the staging area using the git add command. The staging area is where you prepare changes to be committed.

```
git add file1.txt
```
Once you've added the changes to the staging area, you can create a commit using the `git commit` command. You'll need to provide a commit message that describes the changes you've made.

```
git commit -m "Updated file1.txt"
```
This will create a new commit with the changes you've made to the file(s) you added to the staging area.

2. **Viewing Commit History:**
To view the commit history for a repository, you can use the git log command. This will show you a list of all the commits made to the repository, along with information about each commit, such as the author, date, and commit message.

```
git log
```
You can also view the changes made in a specific commit using the git show command followed by the commit hash.

```
git show 1234567
```
3. **Reverting Commits:**
If you need to revert a commit, you can use the git revert command. This creates a new commit that undoes the changes made in the specified commit.

```
git revert 1234567
```
This will create a new commit that undoes the changes made in the commit with the hash 1234567.

<img width="600" alt="git commit" src="https://user-images.githubusercontent.com/57245377/221580962-96f37441-0332-44d9-82c8-8219cd3cbe68.png">


## Stages of a file - Untracked, Staged, Tracked & Modified/Dirty
In Git, there are four stages that a file can be in: untracked, staged, tracked, and modified/dirty. 

### Untracked
When you create a new file in your repository, or if you have an existing file that you have not yet added to Git, it is considered "`untracked`". This means that Git is not currently monitoring changes to the file, and it will not be included in any commits until you add it to the staging area.

To add an untracked file to the staging area, you can use the git add command:
```
git add filename.txt
```
### Staged
Once a file has been added to the staging area, it is considered "`staged`". This means that Git is now monitoring changes to the file, and the changes will be included in the next commit.

To view the files that are currently staged, you can use the git status command:
```
git status
```
This will show you a list of all the files in the repository, along with their status (untracked, modified, or staged).

### Tracked
When you have committed changes to a file in your Git repository, the file is considered `tracked`. This means that Git is keeping a record of the changes made to the file, and you can view the commit history for the file using the git log command.

### Modified/Dirty
If you make changes to a file that is already tracked by Git, it is considered `modified` or `dirty`. This means that Git has detected changes to the file since the last commit, but the changes have not yet been added to the staging area.

To add the changes to the staging area, you can use the git add command:
```
git add filename.txt
```
Once the changes have been added to the staging area, you can create a commit to save them to the repository.

Screenshot:

<img width="600" alt="git stages" src="https://user-images.githubusercontent.com/57245377/221581022-2e0363f1-70c5-4ecf-88f3-068844a42737.png">


## .gitignore
in Git, the `.gitignore` file is a text file that contains a list of patterns that Git should ignore when tracking files in a repository. These patterns can be file names, directories, or wildcards that match a certain pattern of files.

When Git is tracking changes to a repository, it uses the `.gitignore` file to determine which files should be excluded from version control. This is useful for preventing unnecessary files from being committed to the repository, such as build artifacts, logs, or temporary files.

Creating a `.gitignore` File
To create a `.gitignore `file, you simply create a new file in the root of your repository named `.gitignore.` You can then add patterns to the file that match the files you want Git to ignore.

For example, to ignore all files with the .log extension, you would add the following line to your .gitignore file:
```
*.log
```

You can also ignore entire directories by specifying the directory name in the .gitignore file:
```
logs/
```
This will ignore all files and directories within the logs/ directory

Example .gitignore contents:

```
# Ignore build directories
build/

# Ignore log files
*.log

# Ignore files with a .tmp extension
*.tmp

```


### Ignoring Tracked Files

If you have already added a file to your Git repository, and you want to start ignoring changes to that file, you can use the `git rm` command with the `--cached` option. This will remove the file from the Git repository, but leave it on your local file system.

```
git rm --cached filename.txt
```
You can then add the file to your `.gitignore` file to ensure it is not tracked by Git in the future.


## Diffing

Diffing is the process of comparing two sets of code or files and identifying the differences between them. It is a fundamental concept in software development and is often used to track changes in code over time, identify bugs or errors, and manage collaboration between multiple developers.

Here are some key concepts related to diffing:

* Changeset: A changeset is a set of differences between two versions of code or files. It can be represented as a patch, which lists the lines of code that have been added, removed, or modified.

* Unified diff format: The unified diff format is a standard way of representing differences between two sets of code or files. It includes information about which lines have been added, removed, or modified, and can be used to apply changes to a file automatically.

* Diff tool: A diff tool is a program or plugin that can be used to compare two sets of code or files and display the differences between them. Some popular diff tools include Git diff, WinMerge, and Beyond Compare.

* Merge conflict: A merge conflict occurs when two or more developers make changes to the same file or code at the same time, and those changes conflict with each other. Diffing can be used to identify merge conflicts so that developers can resolve them before merging changes into the main codebase.

* Code review: Diffing is often used in code review to allow other developers to review changes made by a developer and suggest improvements or identify issues.Changeset: A changeset is a set of differences between two versions of code or files. It can be represented as a patch, which lists the lines of code that have been added, removed, or modified.

* Unified diff format: The unified diff format is a standard way of representing differences between two sets of code or files. It includes information about which lines have been added, removed, or modified, and can be used to apply changes to a file automatically.

* Diff tool: A diff tool is a program or plugin that can be used to compare two sets of code or files and display the differences between them. Some popular diff tools include Git diff, WinMerge, and Beyond Compare.

* Merge conflict: A merge conflict occurs when two or more developers make changes to the same file or code at the same time, and those changes conflict with each other. Diffing can be used to identify merge conflicts so that developers can resolve them before merging changes into the main codebase.

* Code review: Diffing is often used in code review to allow other developers to review changes made by a developer and suggest improvements or identify issues.

```git
$ git diff
diff --git a/index.html b/index.html
index 67a97c3..ce013b3 100644
--- a/index.html
+++ b/index.html
@@ -1,3 +1,4 @@
 <html>
 <head>
+  <title>Welcome to my website</title>
 </head>
 <body>
```


## Log command
The git log command displays a list of commit history for a Git repository. By default, it displays the most recent commits first. The output includes the commit message, author, date, and commit hash.

Example commands:

git log - shows the commit history
git log --oneline - shows a more compact version of the commit history with only the commit hash and message


## Reset and Revert

In Git, `reset` and `revert` are two commands that can be used to undo changes in a repository, but they do so in different ways.

### Git Reset
The git reset command is used to move the HEAD pointer to a specific commit in the repository, effectively "rewinding" the history of the repository to that point. This can be useful for undoing commits or un-staging changes.

There are three different modes of git reset: `soft`, `mixed`, and `hard`.

* `git reset --soft`: This mode moves the HEAD pointer to the specified commit, but leaves the changes from subsequent commits in the staging area. This allows you to make changes to the staging area before committing the changes again.

* `git reset --mixed`: This mode is the default mode and moves the HEAD pointer to the specified commit and removes the changes from subsequent commits from the staging area. The changes will still be present in your working directory, and you can make changes to them before committing the changes again.

* `git reset --hard`: This mode moves the HEAD pointer to the specified commit and removes all changes from subsequent commits. This means that any changes you have made to the files in your working directory will be permanently lost.

### Git Revert
The `git revert` command, on the other hand, is used to create a new commit that undoes the changes made in a specific commit. This allows you to undo changes without rewriting the history of the repository.

When you use `git revert`, Git will create a new commit that contains the changes necessary to undo the specified commit. This new commit will be added to the repository, and the repository history will reflect the fact that the changes have been undone.

When to Use Reset and Revert
In general, you should use git revert if you want to undo changes in a repository without rewriting the history. This is useful if you have already pushed the changes to a remote repository and other developers have already pulled the changes.

You should use git reset if you want to "rewind" the history of a repository, either to undo commits or to un-stage changes. This is useful if you have not yet pushed the changes to a remote repository and you want to change the commit history.


Example commands:
```
git reset HEAD~1 // undo the last commit
git revert HEAD // create a new commit that undoes the changes made in the last commit
```


## Cherry Pick
git cherry-pick is a Git command that allows you to apply a specific commit from one branch to another. This can be useful when you want to pick and apply only specific changes from one branch to another.

Here are the steps to use git cherry-pick:

* First, ensure that you are on the branch where you want to apply the changes.
```
$ git checkout target_branch
```
* Next, identify the commit hash of the commit that you want to cherry-pick. You can get the commit hash by running the git log command.
```
$ git log
```
* Once you have the commit hash, use git cherry-pick command to apply the changes to the target branch.
```
$ git cherry-pick commit_hash
```
* If the changes conflict with other changes in the target branch, Git will prompt you to resolve the conflicts. You will need to manually resolve the conflicts before proceeding.

* Finally, commit the changes with a new commit message.
```
$ git commit
```
Some additional options you can use with git cherry-pick:

`-n` or `--no-commit`: This option allows you to apply the changes without committing them. You will need to manually commit the changes later.

`-x` or `--keep-redundant-commits`: This option adds a note to the commit message indicating that the changes were cherry-picked from another commit.

`--edit`: This option opens the commit message in an editor, allowing you to modify the message before committing the changes.

Example commands:

``` 
git cherry-pick <commit hash>  //apply the commit with the given hash to the current branch
```

## Merge conflicts
A merge conflict in Git occurs when two branches have made different changes to the same file or files, and Git is unable to automatically merge the changes.

When Git encounters a merge conflict, it will pause the merge process and mark the conflicted files as "unmerged". Git will then prompt you to manually resolve the conflict before you can proceed with the merge.

Here's an example scenario where a merge conflict could occur:

* You create a new branch off of the main branch called `new_feature`.

* You make some changes to a file called fileA on the new_feature branch, and commit the changes.

* Meanwhile, someone else makes changes to the same fileA on the main branch, and also commits the changes.

* When you try to merge the `new_feature` branch back into main, Git will detect a conflict because both branches have made changes to fileA.

* Git will prompt you to manually resolve the conflict by editing the file, identifying and removing the conflicting code, and then committing the changes.


### Steps to resolve Merge Conflict:


1. Use git status to identify the files that have conflicts.

```git 
git status
On branch new_feature
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	fileA

no changes added to commit (use "git add" and/or "git commit -a")
```
2. Open the file(s) in question and identify the conflicting code. The code will be marked with conflict markers <<<<<<<, =======, and >>>>>>>.
```
<<<<<<< HEAD
// code from the main branch
=======
// your code from the new_feature branch
>>>>>>> new_feature
```
3. Remove the conflict markers and decide which code to keep. This may involve manually merging the changes from both branches, or discarding one set of changes entirely.

// your final merged code
Save the file, and then use git add to mark the file as resolved.
```
$ git add fileA
```
4. Use git status to ensure that all conflicts have been resolved.
```
$ git status
On branch new_feature
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   fileA
```
5. Finally, commit the changes with a new commit message.
```
$ git commit
```

## Stashing

Stashing is a feature in Git that allows you to temporarily save changes that are not yet ready to be committed, so that you can switch to another branch or work on a different task without losing your progress.

When you stash your changes, Git will store them in a special "stash" object, which you can later retrieve and apply to your working directory.

### Example Scenario

* You are working on a branch called new_feature, and have made some changes to several files.

* Suddenly, you realize that you need to switch to a different branch to fix a critical bug.

* You don't want to commit your changes to the new_feature branch yet, because they are not complete.

* Instead, you can stash your changes, switch to the main branch, fix the bug, and then retrieve your stashed changes when you switch back to the new_feature branch.


### How to use Stashing

Here are the basic steps to stash and retrieve changes in Git:

1. To stash your changes, use the git stash command.
```
$ git stash
Saved working directory and index state WIP on new_feature: 1234567 Add new feature
```
Git will save your changes to a special stash object, and remove them from your working directory.

2. You can now switch to a different branch, or work on a different task.

When you're ready to retrieve your stashed changes, use the git stash apply command.
```
$ git stash apply
```
Git will retrieve your stashed changes, and apply them to your working directory.

3. If you have multiple stashes, you can specify which stash to apply by passing the stash number as an argument.

```
$ git stash apply stash@{1}
```

4. If you want to permanently remove a stash, use the git stash drop command.
```
$ git stash drop stash@{1}
```

## Remote

In Git, a remote is a copy of a Git repository that is hosted on a separate server or location from your local machine. When you clone a repository, Git automatically sets up a remote named "origin" that points to the repository you cloned from. You can add additional remotes using the git remote add command, and then fetch changes from those remotes using git fetch. You can also push your local changes to a remote using git push, and pull changes from a remote using git pull. Remotes are an essential part of collaborating on a Git project with other developers.

## Git and GitHub

Git is a distributed version control system for tracking changes in source code during software development. GitHub and GitLab are web-based platforms that provide a graphical interface for managing Git repositories.

## Pull & Push

Git is a distributed version control system that allows multiple developers to work on the same codebase simultaneously. Push and pull are two of the most common Git commands that allow developers to share code changes with each other.

push command is used to upload local repository content to a remote repository.
pull command is used to download remote repository content to a local repository.

## GitHub & GitLab

GitHub and GitLab are web-based platforms that provide a graphical interface for managing Git repositories. These platforms are used by developers to collaborate on code, track changes, and manage software development projects.

GitHub is a web-based Git repository hosting service that offers collaboration features such as bug tracking, feature requests, task management, and wikis for every project.
GitLab is another web-based Git repository hosting service that offers similar features to GitHub, but it is open-source and can be self-hosted.
## Merge Request
A Merge Request is a request to merge changes made to a source code repository from one branch to another. In other words, it is a way for developers to propose changes to the main codebase and request that those changes be incorporated.

Here are the key components of a Merge Request:

* Source branch: This is the branch that contains the changes that the developer wants to merge into the target branch.

* Target branch: This is the branch that the developer wants to merge the changes into. Usually, this is the main branch, such as the master branch.

* Changes: The changes made to the source branch are displayed in the Merge Request. The changes could include additions, deletions, and modifications to the code.

* Comments: Developers can add comments to the Merge Request to explain the changes they made and why they are proposing them.

* Reviews: Other developers can review the Merge Request and leave comments, suggestions, or feedback on the changes made.

* Approval: Once the Merge Request has been reviewed and all issues have been addressed, it can be approved and merged into the target branch.

```
git checkout main
git merge my-feature-branch
```

## Pull Request
A Pull Request is a feature in GitHub that allows developers to propose changes to a project's codebase. This feature enables developers to collaborate on code changes, review each other's work, and merge changes into the main codebase.

## Forking
Forking is the process of creating a copy of a repository in GitHub or GitLab. This feature enables developers to work on a codebase without affecting the original codebase. Forking is often used when developers want to contribute to a project, but they don't have permission to make changes to the original codebase.

Forking also enables developers to experiment with new features or functionality without affecting the original codebase. Once the changes have been made, developers can submit a Pull Request or Merge Request to merge the changes back into the original codebase.


