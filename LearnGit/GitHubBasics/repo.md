# Creating and Connecting a GitHub Repository

## Create a Repository on GitHub

1. Sign in to GitHub.
2. Create a new repository.
3. Give it a clear name, such as `LearnGit`.
4. Add a short description explaining its purpose.
5. Choose public or private visibility.
6. If you already have a local project with files, create the GitHub repository without adding another README, license, or `.gitignore` during setup. This avoids an unrelated initial commit that can complicate the first push.

## Local and Remote Repositories

The local repository is on your computer. The remote repository is hosted on GitHub. Git connects them using a remote URL.

The remote name `origin` is a conventional nickname. It is not a special GitHub account or a branch.

## Add and Inspect a Remote

The remote is configured once for a local repository. You can inspect its name and URL to check that it points to the intended GitHub repository.

A remote URL may use HTTPS or SSH. HTTPS commonly uses browser-based authentication or a credential manager. SSH uses a key pair configured with GitHub.

## Push and Pull

**Push** sends local commits to a remote branch. **Pull** retrieves remote changes and integrates them into the current local branch.

Before pushing, make sure the intended branch is checked out and that your work has been committed.

## Clone

Cloning creates a local copy of an existing remote repository, including its history. It is useful when joining an existing project or working on another computer.

## Troubleshooting

- **Authentication failed:** check that the account or SSH key has permission to access the repository.
- **Repository not found:** check the remote URL and repository permissions.
- **Push rejected:** the remote may contain commits that are not in the local branch. Retrieve and integrate those changes before trying again.
- **Wrong remote:** inspect the remote URL and correct it before pushing.
