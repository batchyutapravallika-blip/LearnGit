# Essential Git Commands

This will explain common Git commands and what they do.

## Identity and Configuration

- `git config --global user.name "Your Name"` sets the author name used for commits across your repositories.
- `git config --global user.email "you@example.com"` sets the author email used for commits.
- `git config --list` displays configuration values Git can read.

These settings identify the author of commits. They do not sign you in to GitHub.

## Starting and Inspecting a Repository

- `git init` creates a new Git repository in the current folder.
- `git status` shows the current branch and the state of tracked and untracked files.
- `git log` displays commit history.
- `git log --oneline` displays a compact commit history.
- `git diff` shows unstaged changes.
- `git diff --staged` shows changes staged for the next commit.

## Staging and Committing

- `git add filename` stages a specific file.
- `git add .` stages changes under the current directory.
- `git commit -m "message"` creates a commit from staged changes.

A commit contains staged changes only. Editing a file after staging it does not automatically update the staged version; stage the new edit again if it should be included.

## Branch Information

- `git branch` lists local branches and marks the current branch.
- `git branch branch-name` creates a branch.
- `git switch branch-name` switches to an existing branch.
- `git switch -c branch-name` creates and switches to a new branch.

## Remote Information

- `git remote -v` lists configured remotes and their URLs.
- `git remote add origin URL` adds a remote named `origin`.
- `git push origin main` sends local commits from `main` to the remote named `origin`.
- `git pull origin main` fetches and integrates changes from the remote `main` branch into the current branch.

## Important Difference: add, commit, and push

- **add** selects changes for the next commit.
- **commit** saves the staged changes in local repository history.
- **push** transfers local commits to a remote repository.

Pushing does not upload uncommitted edits. Those edits must first be staged and committed.

## Useful Habit

Check the repository state before and after important operations. Reading the output of `git status` helps prevent accidental commits, pushes, and branch changes.
