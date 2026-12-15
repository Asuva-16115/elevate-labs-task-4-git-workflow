# DevOps Git Workflow Lab

## 1. Project Overview

This project demonstrates practical Git version-control practices through a structured DevOps workflow. It covers repository management, branching strategies, feature development, GitHub Pull Requests, merge conflict resolution, and project documentation.

## 2. Project Objectives

- Understand Git repository management.
- Implement feature-based branching.
- Maintain meaningful commit history.
- Practice GitHub Pull Request workflows.
- Demonstrate merge conflict resolution.
- Organize project documentation.
- Apply `.gitignore` best practices.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Remote repository and collaboration |
| HTML5 | Demo web page |
| Visual Studio Code | Development environment |

## 4. Project Structure

    task-4/
    ├── .github/
    │   └── PULL_REQUEST_TEMPLATE/
    │       └── pull_request_template.md
    ├── docs/
    │   ├── branching-strategy.md
    │   └── git-workflow.md
    ├── screenshots/
    ├── src/
    │   └── index.html
    ├── .gitignore
    └── README.md

## 5. Branching Strategy

| Branch | Purpose |
|---|---|
| main | Stable project version |
| dev | Development and integration |
| feature/deployment-status | Deployment status feature |
| feature/update-heading | Application heading update |

## 6. Git Workflow Implemented

1. Initialized the local Git repository.
2. Created and configured the main and dev branches.
3. Created separate feature branches.
4. Implemented application changes.
5. Committed changes using descriptive commit messages.
6. Connected the local repository to GitHub.
7. Pushed branches to the remote repository.
8. Created and merged a feature Pull Request.
9. Practiced Git stash and stash pop.
10. Introduced and resolved a merge conflict.
11. Updated remote branches with the latest changes.

## 7. Merge Conflict Demonstration

A merge conflict was intentionally introduced by modifying the same HTML heading in two branches.

The conflict was resolved by combining both changes into the following heading:

`DevOps Git Workflow Lab - Development & Feature Release`

The resolution was committed and pushed to the remote development branch.

## 8. Useful Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git branch` | List branches |
| `git switch -c dev` | Create and switch branches |
| `git add .` | Stage changes |
| `git commit -m "message"` | Commit changes |
| `git push origin dev` | Push development branch |
| `git stash` | Temporarily save changes |
| `git stash pop` | Restore stashed changes |
| `git merge branch-name` | Merge another branch |
| `git status` | Check repository status |
| `git log --oneline --graph` | View commit history |

## 9. Key Learnings

- Git repository initialization and management.
- Branch-based development.
- Remote repository synchronization.
- Pull Request collaboration.
- Merge conflict identification and resolution.
- Stashing and restoring changes.
- Commit history management.
- Project documentation.

## 10. Project Outcome

Successfully developed a Git-based DevOps project demonstrating practical version control, branching, collaboration, and merge conflict resolution using Git and GitHub.