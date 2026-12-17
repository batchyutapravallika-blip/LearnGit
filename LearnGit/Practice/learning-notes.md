# Git and GitHub Learning Notes

## Key Differences

### Git vs GitHub

Git is the version control system that tracks project history. GitHub is an online service that hosts Git repositories and supports collaboration.

### git add vs git commit vs git push

- `git add` stages changes.
- `git commit` saves staged changes in local history.
- `git push` sends local commits to a remote repository.

### git remote add origin vs git add

- `git remote add origin URL` registers a remote repository address under the name `origin`.
- `git add` stages file changes for a commit.

They have different purposes despite both containing the word `add`.

### git pull vs git push

- Pull retrieves and integrates remote changes into the current branch.
- Push sends local commits to a remote branch.

### Merge vs Pull Request

A merge is the Git operation that integrates histories. A Pull Request is a GitHub collaboration feature used to propose, discuss, and review changes before merging.

### Reset vs Revert

Reset moves a branch reference and may change the staging area or working directory. Revert creates a new commit that reverses an earlier commit's changes.

## What Is a Commit Hash?

A commit hash is an identifier generated from a commit's contents and metadata. Git uses it to identify a particular commit. A shortened hash is often enough to refer to a commit in everyday commands, provided it is unambiguous in the repository.

## What Is HEAD?

`HEAD` usually points to the currently checked-out branch. When a branch is checked out, `HEAD` identifies the commit at the tip of that branch. In a detached HEAD state, it points directly to a commit instead of a branch.

## What Is .gitignore?

A `.gitignore` file lists intentionally untracked files and patterns that Git should ignore. It is commonly used for build output, temporary files, local environment settings, and editor-specific files.

A `.gitignore` rule does not automatically stop tracking a file that is already tracked by Git.

## What Is a Merge Conflict?

A merge conflict happens when Git cannot automatically combine changes. The conflicting file must be edited into the intended final form, staged, and included in the completed merge.

## Good Git Habits

1. Check status frequently.
2. Make small, focused commits.
3. Write meaningful commit messages.
4. Use descriptive branch names.
5. Review diffs before committing and merging.
6. Keep secrets out of repositories.
7. Be cautious with destructive commands.
8. Use Pull Requests for collaborative review.
