# Git Collaboration Lab

## Overview

A hands-on Git project simulating multiple developers working on a shared application. The project covers branch management, code integration, merge conflict resolution and safe commit reversion.

## Objectives

- Create and manage feature branches.
- Understand branch isolation.
- Perform fast-forward and three-way merges.
- Resolve merge conflicts manually.
- Revert unwanted commits.
- Manage remote repositories.

## Commands Used

| Command | Description |
|---|---|
| `git init` | Initialize a repository |
| `git status` | Check repository status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Commit staged changes |
| `git branch` | List local branches |
| `git branch -M main` | Rename the current branch |
| `git branch <name>` | Create a branch |
| `git switch <branch>` | Switch between branches |
| `git switch -c <branch>` | Create and switch to a branch |
| `git merge <branch>` | Merge branches |
| `git revert <commit-id>` | Reverse a commit |
| `git log --oneline` | View commit history |
| `git log --oneline --graph --all` | Visualize branch relationships |
| `git remote add origin <url>` | Configure a remote repository |
| `git push -u origin main` | Push main and establish upstream tracking |
| `git push --all origin` | Push all local branches |

## Tools Used

- Ubuntu Linux (WSL2)
- Git
- GitHub
- Bash
- Nano

## Key Takeaways

- Feature branches allow independent development.
- Merge conflicts require manual intervention when Git cannot reconcile changes.
- Git revert safely reverses changes while preserving commit history.
- Remote repositories enable collaborative development and version control.
