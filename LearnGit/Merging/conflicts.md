# Understanding and Resolving Merge Conflicts

## What Is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes. One common example is when two branches modify the same part of the same file in different ways.

A conflict is not a sign that the repository is broken. It means a person must decide how the final content should look.

## Conflict Markers

During a conflicted merge, Git may place markers in the affected file:

- `<<<<<<<` marks the beginning of one side of the conflict.
- `=======` separates the two versions.
- `>>>>>>>` marks the end of the other side.

The text between the markers represents competing changes. The marker lines are temporary and must not remain in the final resolved file.

## Resolution Process

1. Read the conflicting section carefully.
2. Understand what each branch was trying to achieve.
3. Decide whether to keep one version or combine both.
4. Edit the file so it contains the intended final content.
5. Remove all conflict markers.
6. Review the complete file, not just the conflicting lines.
7. Mark the file as resolved by staging the corrected version.
8. Complete the merge with a merge commit if Git requires one.
9. Run tests and inspect the final result.

## Avoiding Conflicts

- Keep branches focused and short-lived.
- Integrate changes regularly.
- Communicate when multiple people edit the same files.
- Split large files into smaller, logically organized files when appropriate.
- Pull or otherwise integrate relevant shared changes before starting work.

## Important

Do not blindly choose one side just to make the conflict disappear. The correct result should preserve the intended behavior from both branches where possible.
