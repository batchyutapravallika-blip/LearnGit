# Branch Management

## What Is a Branch?

A branch is a movable reference to a line of development. It allows work on a feature or fix to happen separately from the main line of development.

The default branch is commonly named `main`. A project can have many other branches.

## Why Use Branches?

- Keep unfinished work separate from stable work.
- Develop multiple features independently.
- Test changes without immediately changing the main branch.
- Make code review easier by proposing a focused set of changes.

## Common Branch Operations

- List local branches to see available branches and the current branch.
- Create a branch when beginning a new task.
- Switch branches to work on a different line of development.
- Create and switch to a branch in one operation.
- Rename a branch when its name is unclear or does not follow the team's naming convention.
- Delete a branch after its work has been merged and is no longer needed.

## Branch Naming

Use short, descriptive names. Examples:
- `feature/login-page`
- `feature/menu-search`
- `bugfix/price-calculation`
- `docs/readme-update`

Avoid vague names such as `new`, `test2`, or `changes`.

## Good Branching Practices

1. Start from an up-to-date base branch.
2. Keep each branch focused on one task.
3. Commit related changes together.
4. Use meaningful commit messages.
5. Merge or open a Pull Request when the work is ready.
6. Remove obsolete branches after confirming they are no longer needed.

## Important

A branch is not a separate copy of the entire project folder. It is a separate line of commit history. Switching branches changes the files in the working directory to match the selected branch.
