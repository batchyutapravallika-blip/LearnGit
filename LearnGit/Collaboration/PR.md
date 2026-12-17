# Pull Requests

## What Is a Pull Request?

A Pull Request (PR) is a GitHub feature for proposing that changes from one branch be integrated into another branch. It gives collaborators a place to inspect code, discuss improvements, request changes, and approve work.

A Pull Request does not automatically mean the changes have been merged.

## Base and Compare Branches

- **Base branch:** the branch that should receive the changes, often `main`.
- **Compare branch:** the branch containing the proposed changes, often a feature branch.

For example, a Pull Request from `feature/login` into `main` uses `main` as the base and `feature/login` as the compare branch.

## Creating a Pull Request

1. Create a feature branch from the appropriate base branch.
2. Make focused changes and commit them.
3. Push the feature branch to GitHub.
4. Open the repository's Pull Requests section.
5. Select the base and compare branches.
6. Review the changed files and write a clear title and description.
7. Create the Pull Request.

## Reviewing a Pull Request

A reviewer should:
- Understand the purpose of the change.
- Read the changed files.
- Check for bugs and unintended side effects.
- Ask clear questions or suggest improvements.
- Approve the work or request changes.

## Merging a Pull Request

After required reviews and checks are complete, an authorized collaborator can merge the Pull Request using the repository's chosen merge method.

Common methods include:
- **Merge commit:** preserves the branch history and creates a merge commit.
- **Squash and merge:** combines the branch's commits into one commit on the base branch.
- **Rebase and merge:** places the feature commits on top of the base branch without a merge commit.

The team should use the method agreed for the project.

## After Merging

Update the local base branch so it includes the merged changes. Remove the feature branch if it is no longer required.
