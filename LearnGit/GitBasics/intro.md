# Introduction to Git

## What Is Git?

Git is  version control system. It records changes made to files so that developers can review earlier versions, work on separate features, and collaborate without passing project folders back and forth.

Git is distributed because each developer can have a complete local copy of the repository and its history.

## Why Use Git?

- It keeps a history of project changes.
- It helps identify when and why a change was made.
- It allows developers to work on separate branches.
- It supports collaboration and code review.
- It provides ways to recover from many common mistakes.

## Repository

A Git repository is a project folder whose changes and history are tracked by Git. The repository's internal data is stored in a hidden `.git` directory.

A repository can be local, hosted on a service such as GitHub, or both.

## The Three Areas of Git

### 1. Working Directory

The working directory contains the checked-out project files. Editing a file changes the working directory, but does not automatically create a commit.

### 2. Staging Area

The staging area contains the exact changes selected for the next commit. Staging lets you choose which parts of your work belong together.

### 3. Repository

The repository stores commits. A commit records staged changes along with information such as its author, date, message, and parent commit.

## Basic Workflow

1. Create or open a Git repository.
2. Edit project files.
3. Review the changes.
4. Stage the changes you want to save.
5. Commit the staged changes with a meaningful message.
6. Push commits to a remote repository when you want to share them.
7. This is how a basic workflow of git looks like

## Git and GitHub

Git is the version control tool. GitHub is an online platform that hosts Git repositories and adds collaboration features such as Pull Requests, Issues, reviews, and project discussions. Git can be used without GitHub.
