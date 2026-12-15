# Git Branching Strategy

## 1. Overview

This project follows a feature-based Git branching strategy to separate stable code, development changes, and individual feature implementations.

## 2. Branch Structure

### Main Branch

- **Name:** `main`
- **Purpose:** Maintains the stable project version.
- Changes are integrated after development and validation.

### Development Branch

- **Name:** `dev`
- **Purpose:** Integrates development changes and feature implementations.
- Acts as the integration branch before changes reach `main`.

### Feature Branches

| Branch | Purpose |
|---|---|
| `feature/deployment-status` | Implements the deployment status section. |
| `feature/update-heading` | Updates the application heading. |

Feature branches isolate changes and help maintain an organized development workflow.

## 3. Workflow

The project follows this branching workflow:

```text
                 main
                   |
                  dev
                   |
          -----------------
          |               |
    feature/          feature/
 deployment-status   update-heading
          |               |
          --------- -------
                   |
             Merge into dev
                   |
           Conflict Resolution
                   |
                  dev
                   |
             Pull Request
                   |
                  main
```

## 4. Branching Best Practices

- Keep the `main` branch stable.
- Use descriptive feature branch names.
- Create meaningful commit messages.
- Avoid unrelated changes in one commit.
- Merge feature branches through Pull Requests where appropriate.
- Resolve merge conflicts carefully.
- Push completed changes to the remote repository.

## 5. Benefits

- Organized development.
- Easier collaboration.
- Better change tracking.
- Reduced risk of unstable changes entering the main branch.
- Improved conflict management.
- Clear separation of responsibilities.