# Github Learning Wiki

## Here are some of the most common Git commands:

## Initializing a Repository
To initialize a Git repository, use the following command:
```
git init
```
This command sets up a new Git repository, creating the necessary files and directories to start tracking changes.

## Cloning a Repository
To clone a repository from a remote source, use the `git clone` command. Replace `<repository-url>` with the actual URL of the repository.
```
git clone <repository-url>
```

## Creating a New Branch and Switching Branches
To create a new branch, use the following command:
```
git branch <branch-name>
```

To switch to a new branch, use: 
```
git checkout <branch-name>
```

Alternatively, you can combine these two steps using:
```
git checkout -b <branch-name>
```

## Committing changes to a branch
After making changes, commit them using:
```
git add .
git commit -m "Your commit message"
```
This adds changes to the staging area and commits them with a message.

## Submitting a pull request
Submitting a pull request is the process of proposing changes to a repository. Here are the steps:

### 1. Fork the Repository:
* Go to the repository on GitHub.
* Click the "Fork" button in the upper right corner to create your copy of the repository.

### 2. Clone the Forked Repository
* Clone your forked repository to your local machine using the `git clone` command.
```
git clone <your-fork-url>
```

### 3. Create a Branch:
* Create a new branch in your local repository for the changes you want to make.
```
git checkout -b <branch-name>
```

### 4. Make Changes:
* Make the necessary changes to the code or documentation.

### 5. Commit Changes:
Commit your changes using the standard Git commit process.
```
git add .
git commit -m "Your commit message"
```

### 6. Push Changes:
* Push your changes to your forked repository on GitHub.
```
git push origin <branch-name>
```

### 7. Create Pull Request:
* Visit your forked repository on GitHub.
* Switch to the branch you just pushed.
* Click the "New pull request" button.
* Select the base repository and branch where you want to merge your changes.
* Provide a title and description for your pull request.
* Click "Create pull request."

### 8. Review and Merge:
* The repository owner or collaborators can review your changes.
* If approved, they can merge your pull request into the main branch.

## Rolling Back Changes
To undo the last commit, use:
```
git reset HEAD^
```

This command resets the index to the previous commit. To discard changes, add `--hard`:
```
git reset --hard HEAD^
```

## Updating Commit Messages
To update the last commit message, use:
```
git commit --amend -m "New commit message"
```

## Resolving Conflicts
Conflicts occur when changes are made to the same lines in different branches. Use:
```
git merge <branch-name>
```
Resolve conflicts manually, then commit the changes.

## Squashing Commits
To combine multiple commits into one, use an interactive rebase:
```
git rebase -i HEAD~n
```
Replace `n` with the number of commits you want to squash. Follow the instructions in the interactive rebase window.


## Rebasing
To rebase a branch onto another, use:
```
git rebase <base-branch>
```

This incorporates changes from the base branch into the current branch.

# Remember, practice is key to mastering Git!
