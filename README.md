# DevOps Git Workflow Lab

## Project Overview

This project demonstrates professional Git version-control practices through a practical DevOps workflow.

It covers repository initialization, branching strategies, feature development, pull requests, merge conflict handling, and GitHub collaboration.

## Objectives

- Understand Git repository management.
- Implement feature-based branching.
- Practice Git commits and meaningful commit messages.
- Work with GitHub Pull Requests.
- Demonstrate merge conflict resolution.
- Maintain project documentation.
- Apply `.gitignore` best practices.

## Technology Stack

- Git
- GitHub
- HTML5
- Visual Studio Code

## Project Structure

```text
task-4/
├── .github/
│   └── PULL_REQUEST_TEMPLATE/
├── docs/
│   ├── branching-strategy.md
│   └── git-workflow.md
├── screenshots/
├── src/
│   └── index.html
├── .gitignore
└── README.md
```

## Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Stable project version |
| `dev` | Development and integration |
| `feature/deployment-status` | Deployment status feature |
| `feature/update-heading` | Application heading update |

## Git Workflow Implemented

1. Initialized a local Git repository.
2. Created and configured the `main` branch.
3. Created a `dev` development branch.
4. Developed features using separate feature branches.
5. Committed changes using descriptive commit messages.
6. Pushed branches to GitHub.
7. Created and merged a Pull Request.
8. Demonstrated Git stash.
9. Created a merge conflict between two branches.
10. Resolved the conflict and completed the merge.

## Merge Conflict Demonstration

A merge conflict was intentionally introduced by modifying the same HTML heading differently in the `dev` and `feature/update-heading` branches.

The conflict was resolved by combining both changes:

```html
<h1>DevOps Git Workflow Lab - Development &amp; Feature Release</h1>
```

The resolved changes were committed and pushed to the remote `dev` branch.

## Useful Git Commands

```bash
git init
git branch
git switch -c dev
git add .
git commit -m "commit message"
git push -u origin dev
git stash
git stash pop
git merge feature/update-heading
git status
git log --oneline --graph --decorate
```

## Key Learnings

- Git repository and branch management.
- Feature-based development workflows.
- Remote repository synchronization.
- Pull Request collaboration.
- Merge conflict identification and resolution.
- Commit history management.
- Documentation and repository organization.

## Project Outcome

Successfully implemented a Git-based DevOps project demonstrating version control, branching, collaboration, and conflict resolution using Git and GitHub.
