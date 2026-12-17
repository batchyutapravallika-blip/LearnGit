# A Simple Team Git Workflow

This workflow is suitable for a small student project or a beginner development team.

## 1. Start With the Main Branch

The `main` branch should contain the stable version of the project. Before beginning a task, make sure your local copy includes the latest shared changes.

## 2. Create a Task Branch

Create a separate branch for each feature, bug fix, or documentation task. Use a name that explains the task, such as `feature/order-history` or `bugfix/total-bill`.

## 3. Make Focused Changes

Work only on the task assigned to the branch. Keep changes small enough for another person to review.

## 4. Commit Your Work

Stage the files that belong to the task and create commits with meaningful messages. A good commit message describes the change, for example, `Add order history display`.

## 5. Push and Open a Pull Request

Push the feature branch to GitHub and open a Pull Request targeting `main`. Explain what changed and how it was checked.

## 6. Review and Improve

A teammate reviews the Pull Request. If changes are requested, update the same feature branch and push the new commit. The Pull Request will show the updated changes.

## 7. Merge and Synchronize

After approval and required checks, merge the Pull Request. Team members then update their local `main` branch before starting new tasks.

## Team Responsibilities

- Communicate before editing files that multiple people are likely to change.
- Do not commit passwords, API keys, tokens, or private data.
- Do not force-push to shared branches unless the team explicitly agrees.
- Resolve review comments before merging.
- Keep the main branch in a working state.

## Example

For a two-person project, one person can work on the menu display while the other works on order history. Each person uses a separate feature branch and opens a Pull Request. The team reviews and merges both changes into `main`.
