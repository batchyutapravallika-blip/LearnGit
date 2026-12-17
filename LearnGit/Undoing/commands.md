# Undoing Changes in Git

Git provides different recovery operations for different situations. Choose an operation based on whether the change is unstaged, staged, or already committed.

## Restore an Unstaged File

`git restore filename` discards unstaged changes in the named file and restores it to the version in the index (normally the last staged version).

This can permanently remove uncommitted edits from that file. Review the file before using it.

## Unstage a File

`git restore --staged filename` removes the file from the staging area but keeps the edits in the working directory.

This is useful when a file was staged accidentally.

## Reset

`git reset` moves the current branch reference to another commit. Its effect on the staging area and working directory depends on the option used.

- `git reset --soft COMMIT` moves the branch reference but keeps changes staged.
- `git reset --mixed COMMIT` moves the branch reference and resets the staging area, while keeping working-directory changes. This is the default reset mode.
- `git reset --hard COMMIT` moves the branch reference and resets both the staging area and working directory to that commit. Uncommitted changes can be lost.

## Revert

`git revert COMMIT` creates a new commit that applies the inverse of the selected commit. It is usually safer for undoing changes that have already been shared with others.

## Which Operation Should You Use?

| Situation | Suitable operation |
|---|---|
| Discard an unstaged file edit | `git restore` |
| Unstage a file but keep its edits | `git restore --staged` |
| Undo a local commit but keep changes staged | `git reset --soft` |
| Undo a local commit and keep edits unstaged | `git reset --mixed` |
| Discard local changes and move to a commit | `git reset --hard` |
| Undo a commit in shared history | `git revert` |

## Safety Rules

- Check the current branch and repository status first.
- Do not use hard reset unless you understand exactly what will be discarded.
- Avoid rewriting commits that other people may already have based work on.
- When in doubt, make a backup branch before experimenting.
