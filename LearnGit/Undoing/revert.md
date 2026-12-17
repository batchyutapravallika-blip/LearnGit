# Git Revert in Detail

## What Does Revert Do?

Revert undoes the effect of an existing commit by creating a new commit. It does not erase the original commit from history.

Suppose a commit adds a heading to a README. Reverting that commit creates another commit that removes the heading. The original commit remains visible in the history.

## Why Revert Is Useful

Revert is useful when a commit has already been pushed or shared. Other collaborators can keep their existing history and receive the new commit that reverses the unwanted change.

## Reverting a Commit

The general form is:

`git revert COMMIT_HASH`

The commit hash identifies the commit whose changes should be reversed. Git prepares a new commit containing the inverse change. Depending on the situation, Git may open an editor for the revert commit message or report a conflict that must be resolved.

## Reverting a Merge Commit

Reverting a merge commit requires extra care because a merge has more than one parent. Git needs to know which parent should be treated as the mainline. Choosing the wrong mainline can produce an unexpected result.

## Reset vs Revert

| Reset | Revert |
|---|---|
| Moves the branch reference | Adds a new commit |
| Can rewrite local history | Preserves existing history |
| Often used for local cleanup | Often used for shared changes |
| Hard reset can discard work | Revert applies an inverse change |

## Best Practice

For a commit already pushed to a shared branch, prefer revert in ordinary team workflows. Coordinate with collaborators before rewriting shared history.
