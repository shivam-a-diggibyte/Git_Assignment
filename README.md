# Git_Assignment

## Overview

This repository contains the completed work for a structured Git training assignment consisting of five practical exercises. The assignment is designed to build hands-on proficiency with Git — progressing from fundamental repository operations to advanced workflows such as conflict resolution, cherry-picking, and history management.

## Objectives

This assignment demonstrates practical competency in the following areas:

- Initializing and managing a local Git repository
- Tracking, staging, and committing changes
- Synchronizing work with a remote repository on GitHub
- Creating and working across multiple branches
- Merging independent lines of development
- Collaborating through pull requests
- Identifying and resolving merge conflicts
- Selectively applying individual commits across branches
- Comparing different strategies for undoing committed changes

## Repository Structure

```
Git_Assignment/
│
├── question-1/         # Git basics: init, commit, log, status, clone, fetch, pull
├── question-2/         # Branching and merging
├── question-3/         # Feature branch, pull request, and conflict resolution
├── question-4/         # Cherry-picking commits
├── question-5/         # Undoing changes: git reset vs. git revert
│
└── README.md            # Assignment overview and documentation (this file)
```

Each `question-X` folder contains the working files associated with that exercise.

## Assignment Summary

| # | Question | Primary Focus |
|---|---|---|
| 1 | Git Basics and Remote Operations | Local workflow, commit history, cloning, fetching, and pulling |
| 2 | Branching and Merging | Creating branches, isolated changes, merging, and pushing |
| 3 | Feature Branch, Pull Request & Conflict Resolution | Collaboration workflow and resolving a merge conflict |
| 4 | Cherry-picking Commits | Selectively applying specific commits across branches |
| 5 | Undoing Changes | Comparing `git reset` and `git revert` |

---

## Detailed Question Breakdown

### Question 1 — Git Basics and Remote Operations

**Objective:** Practice the complete local Git workflow, then extend it to working with a remote repository.

**What this question covers:**

- Creating a new, empty Git repository
- Creating a file and recording the first commit
- Viewing the repository's commit history
- Modifying a previously committed file
- Confirming that the modified file is correctly detected as changed and unstaged
- Staging and committing the new changes
- Cloning the repository from GitHub into a separate local copy
- Fetching any changes made to the original repository after the clone was created
- Pulling and merging those fetched changes into the local copy

---

### Question 2 — Branching and Merging

**Objective:** Practice isolating work on a separate branch and reintegrating it into the main line of development.

**What this question covers:**

- Cloning the repository from GitHub
- Creating a new branch
- Switching to the newly created branch
- Making changes to the code while on that branch
- Committing those changes to the new branch
- Switching back to the original branch
- Merging the new branch into the original branch
- Pushing the merged changes back to GitHub

---

### Question 3 — Feature Branch, Pull Request, and Resolving a Merge Conflict

**Objective:** Simulate a real-world collaboration scenario involving a feature branch, a pull request, and a conflicting change made in parallel — and resolve the resulting conflict.

**What this question covers:**

- Creating a feature branch and switching to it
- Making and committing changes to a file on the feature branch
- Pushing the feature branch to GitHub and opening a pull request
- Simulating a second contributor making a conflicting change directly on the master branch
- Committing and pushing that conflicting change to the master branch
- Identifying the resulting conflict that appears in the pull request
- Resolving the conflict using an interactive rebase

---

### Question 4 — Cherry-picking Commits

**Objective:** Practice selectively applying individual commits from one branch onto another, without merging the entire branch.

**What this question covers:**

- Creating a feature branch and switching to it
- Making and committing a change to a file
- Repeating the change-and-commit process to build up a short sequence of commits
- Identifying the specific commit(s) to be applied elsewhere, using their commit hash
- Switching to the target branch where the change should be applied
- Applying the selected commit(s) onto the target branch

---

### Question 5 — Undoing Changes: git reset vs. git revert

**Objective:** Compare two different approaches to undoing previously committed changes, and understand how each affects commit history.

**What this question covers:**

- Creating a feature branch and building up a short sequence of commits on it
- Reviewing the commit history and identifying a commit to reset to
- Using `git reset` to move the branch back to that commit
- Verifying the effect of the reset by reviewing the commit history again
- Reviewing the commit history and identifying a separate commit to reverse
- Using `git revert` to create a new commit that undoes that change
- Verifying the effect of the revert by reviewing the commit history again
- Identifying and documenting the difference in how commit history appears after a reset compared to after a revert

---

## Purpose

This repository serves as evidence of practical, hands-on training in Git version control, covering both everyday workflows and more advanced collaboration and history-management scenarios.

## Author

**shivam-a-diggibyte**
