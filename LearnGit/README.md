# LearnGit

## About This Project

LearnGit is a hands-on learning repository for understanding Git and GitHub. It contains concise explanations, examples, workflows, and practice notes covering the everyday Git tasks used in software development.

## Learning Goals

By completing this repository, you will understand how to:
- Track changes in a project with Git.
- Create commits and inspect project history.
- Connect a local repository to GitHub.
- Work with branches and merge changes.
- Undo mistakes safely.
- Resolve merge conflicts.
- Collaborate through Pull Requests.

## Repository Structure

- `GitBasics/` — repositories, working tree, staging, commits, and common commands.
- `GitHubBasics/` — GitHub repositories, remotes, push, pull, and clone.
- `Branching/` — creating, switching, comparing, and deleting branches.
- `Merging/` — merging branches and resolving conflicts.
- `Undoing/` — restoring files, resetting commits, and reverting changes.
- `Collaboration/` — Pull Requests and a team workflow.
- `Practice/` — a record of practical exercises and useful notes.

## Git's Three Main Areas

1. **Working directory:** the files you are currently editing.
2. **Staging area:** the changes selected for the next commit.
3. **Repository:** the committed project history stored by Git.

A typical workflow is: edit files, stage selected changes, commit them, and push commits to a remote repository when you want to share them.

## Important Terms

- **Repository:** a project whose history is tracked by Git.
- **Commit:** a saved snapshot of staged changes.
- **Branch:** an independent line of development.
- **Remote:** a version of the repository hosted elsewhere, commonly on GitHub.
- **Merge:** combining changes from another branch into the current branch.
- **Pull Request:** a GitHub proposal to review and merge changes.

## Safe Practice

Use a test branch or a disposable practice repository when experimenting with commands that can discard work. In particular, understand the effect of a hard reset before using it. Never rewrite shared history without coordinating with collaborators.

## Suggested Learning Order

Start with Git basics, connect the project to GitHub, practise branches, merge changes, learn recovery operations, resolve a deliberate conflict, and finish with the collaboration workflow.
