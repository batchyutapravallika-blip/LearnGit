# Merging Branches

## What Is a Merge?

A merge integrates changes from one branch into another. The branch currently checked out is normally the branch that receives the changes.

For example, to integrate a completed feature branch into `main`, switch to `main` first and then merge the feature branch.

## Typical Merge Workflow

1. Finish and commit the work on the feature branch.
2. Switch to the destination branch.
3. Make sure the destination branch has the latest required changes.
4. Merge the feature branch into the destination branch.
5. Review the result and run tests.
6. Push the updated destination branch to the remote repository.
7. Delete the feature branch when it is no longer needed.

## Fast-Forward Merge

A fast-forward merge is possible when the destination branch has not advanced independently since the feature branch was created. Git can move the destination branch pointer forward to include the feature commits.

## Three-Way Merge

When both branches have new commits, Git uses a common ancestor and the two branch tips to combine their changes. This commonly creates a merge commit that records the integration.

## Merge Commit

A merge commit has more than one parent and records that separate lines of development were brought together.

## After a Merge

Always inspect the repository status and the resulting changes. A successful merge does not guarantee that the application works correctly; run the project's tests or build process where available.
