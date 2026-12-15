# Git Workflow Documentation

## 1. Repository Initialization

Initialized the project as a local Git repository.

```bash
git init
git branch -M main
```

## 2. Branch Creation

Created separate branches to organize development and feature implementation.

```bash
git switch -c dev
git switch -c feature/deployment-status
```

Feature branches isolate individual changes from the development branch.

## 3. Feature Development

Implemented the deployment status section in the HTML application.

```bash
git add src/index.html
git commit -m "feat: add deployment status monitoring section"
```

## 4. Remote Repository Configuration

Connected the local repository to GitHub.

```bash
git remote add origin <repository-url>
```

Published the branches to GitHub:

```bash
git push -u origin main
git push -u origin dev
git push -u origin feature/deployment-status
```

## 5. Pull Request Workflow

Created a Pull Request from `feature/deployment-status` into `dev`.

The Pull Request was reviewed and merged through GitHub.

Synchronized the local development branch:

```bash
git switch dev
git pull origin dev
```

## 6. Git Stash

Used Git stash to temporarily save uncommitted changes while switching branches.

```bash
git stash push -m "feature heading change"
git stash pop
```

This allowed the changes to be restored on the intended feature branch.

## 7. Merge Conflict Demonstration

Modified the same HTML heading independently in two branches:

- `dev`: Development heading.
- `feature/update-heading`: Feature Release heading.

Merged the feature branch into `dev`:

```bash
git merge feature/update-heading
```

Git detected a content conflict in `src/index.html`.

## 8. Conflict Resolution

Resolved the conflict by combining both heading changes:

```html
<h1>DevOps Git Workflow Lab - Development &amp; Feature Release</h1>
```

Staged and committed the resolution:

```bash
git add src/index.html
git commit -m "merge: resolve heading conflict between dev and feature"
```

## 9. Remote Synchronization

Published the completed development changes:

```bash
git push origin dev
git push -u origin feature/update-heading
```

## 10. Verification

Used the following commands to inspect repository status and commit history:

```bash
git status
git branch
git log --oneline --graph --decorate
git remote -v
```

These commands helped verify branch organization, working-tree status, remote configuration, and project history.

## 11. Git Workflow Outcome

Successfully demonstrated repository initialization, branch management, feature development, remote synchronization, Pull Requests, Git stash, and merge conflict resolution using Git and GitHub.