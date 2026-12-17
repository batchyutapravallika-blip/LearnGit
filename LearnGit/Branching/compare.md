# Comparing Branches and Changes

Comparing branches helps you understand what differs before merging or opening a Pull Request.

## What Can Be Compared?

- The files changed between two branches.
- The lines added or removed in those files.
- The commits present on one branch but not the other.
- Whether a feature branch is ahead of or behind the main branch.

## Reading a Diff

A diff shows changes between versions:
- Lines beginning with `+` are additions.
- Lines beginning with `-` are removals.
- Context lines are shown to help locate the change.

A diff is a review tool. It does not modify the files by itself.

## Compare Before Merging

Before merging a feature branch:
1. Confirm which branch is the destination.
2. Review the commits that will be introduced.
3. Inspect the file differences.
4. Check for unrelated changes or accidental files.
5. Run relevant tests, if the project has them.

## GitHub Comparison

GitHub can compare branches and display the changes that would be included in a Pull Request. The base branch is the branch that will receive the changes, and the compare branch contains the proposed work.

For example, when proposing `feature/menu-search` into `main`, `main` is the base and `feature/menu-search` is the compare branch.

## Review Checklist

- Does each change belong to the task?
- Are temporary or generated files included accidentally?
- Are names and formatting consistent?
- Is documentation updated where needed?
- Could the change break existing behavior?
