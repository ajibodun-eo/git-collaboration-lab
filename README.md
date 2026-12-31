# Git Collaboration Lab

## Overview

A hands-on Git and GitHub project covering version control, branching, merging, conflict resolution, remote repository management and collaborative development workflows.

## Objectives

- Manage branches and commits.
- Perform fast-forward and three-way merges.
- Resolve merge conflicts.
- Revert unwanted changes.
- Manage and synchronize remote repositories.
- Create and merge pull requests.
- Safely delete merged branches.

## Commands Used

| Command | Description |
|---|---|
| `git init` | Initialize a Git repository |
| `git status` | Check repository status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Commit staged changes |
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git branch -M main` | Rename the current branch to main |
| `git branch <name>` | Create a new branch |
| `git switch <branch>` | Switch to another branch |
| `git switch -c <branch>` | Create and switch to a new branch |
| `git merge <branch>` | Merge a branch into the current branch |
| `git revert <commit-id>` | Reverse a commit by creating a new commit |
| `git log --oneline` | Display summarized commit history |
| `git log --oneline --graph --all` | Visualize branch and commit history |
| `git remote add origin <url>` | Connect a local repository to a remote repository |
| `git push -u origin main` | Push main and establish upstream tracking |
| `git push --all origin` | Push all local branches |
| `git clone <url>` | Create a local copy of a remote repository |
| `git fetch origin` | Retrieve remote changes without integrating them |
| `git pull` | Retrieve and integrate remote changes |
| `git push` | Send local commits to the remote repository |
| `git push -u origin <branch>` | Push a branch and establish upstream tracking |
| `git branch --merged main` | List local branches fully merged into main |
| `git branch -d <branch>` | Safely delete a local branch |
| `git push origin --delete <branch>` | Delete a remote branch |

## Tools Used

- Ubuntu (WSL2)
- Git
- GitHub
- Bash
- Nano

## Key Takeaways

- Branches allow independent development without affecting the main codebase.
- Merge conflicts can be resolved manually.
- Git revert preserves commit history while reversing changes.
- Pull requests enable code review before merging.
- Local and remote repositories require synchronization.
- Merged branches can be deleted without losing their integrated changes.
