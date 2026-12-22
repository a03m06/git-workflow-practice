"#Practice Repo" 
# Git & GitHub Workflow Practice

This repository documents my hands-on practice with professional Git workflows, including **feature branching**, **rebasing**, **Pull Requests (PRs)**, and **Squash and Merge**.

---

## Step-by-Step Workflow Executed

### 1. Repository Setup & Initial Push
Created a local repository, initialized the `main` branch, connected it to GitHub, and pushed the first file:
```bash
mkdir git-workflow-practice
cd git-workflow-practice
git init -b main
echo "Version 1: Initial Setup" > app.txt
git add app.txt
git commit -m "Initial commit"
git remote add origin https://github.com
git push -u origin main
```

### 2. Feature Branching (`One Branch Per Feature`)
Created an isolated branch (`feat/user-greeting`) to build a new feature without touching `main`, making multiple work-in-progress (`wip`) commits:
```bash
git checkout -b feat/user-greeting
echo "Hello from feature branch!" >> app.txt
git add app.txt
git commit -m "wip: add basic greeting"

echo "Have a great day!" >> app.txt
git add app.txt
git commit -m "add second greeting line"
```

### 3. Simulating Concurrent Updates on `main`
Switched back to `main` and pushed an update to simulate a teammate merging code while my feature was still in progress:
```bash
git checkout main
echo "# Practice Repo" > README.md
git add README.md
git commit -m "Add README to main"
git push origin main
```

### 4. Rebasing onto `main`
Replayed my feature branch commits on top of the latest `main` commit so the project history stays a clean, straight line:
```bash
git checkout feat/user-greeting
git rebase main
git push -u origin feat/user-greeting
```

### 5. Pull Request & Squash and Merge
1. Opened a Pull Request on GitHub from `feat/user-greeting` into `main` with a clear title and description.
2. Selected **Squash and merge** to combine all rough `wip` commits into **one clean commit** on `main`, then deleted the remote feature branch.
3. Synced the local repository and cleaned up the local branch:
```bash
git checkout main
git pull
git branch -d feat/user-greeting
git log --oneline
```

---

## Key Doubts & Troubleshooting Notes

* **What does `echo "text" > file.txt` vs `>>` mean?**
  * `>` writes text into a file and **overwrites** existing content.
  * `>>` **appends** text to a new line at the bottom without erasing existing content.
* **What do branch names like `feat/user-greeting` and `wip` mean?**
  * `feat/<task-name>` is a naming convention to organize feature branches (`fix/` is used for bug fixes).
  * `wip` stands for **Work In Progress**—used for quick, unfinished checkpoints before squashing.
* **Mistyped Remote URL (`Repository not found`)**
  * **Issue:** Missing `/` or full repo path in `origin` caused `git push` to fail.
  * **Fix:** Updated the remote URL cleanly using `git remote set-url origin https://github.com` and verified with `git remote -v`.
* **Discarding Accidental File Edits on `main`**
  * **Issue:** Accidentally wrote text into `app.txt` on `main`; `git reset app.txt` only unstaged the file without removing the text.
  * **Fix:** Used `git restore app.txt` to revert the file's content back to the last commit.
* **Renaming `Readme.md` to `README.md` on Windows**
  * **Issue:** Because Windows is case-insensitive, creating `README.md` when `Readme.md` already existed edited the existing file instead of creating a new one, and standard renames were ignored by Git.
  * **Fix:** Used `git mv Readme.md README.md` followed by `git add README.md` so Git explicitly tracked the capitalization change.




---

## Exercise 2: Triggering & Resolving a Merge Conflict

### What Happened & Why
A merge conflict occurs when **two different branches modify the exact same line** of a file. Git pauses the merge and asks the developer to manually choose which version to keep.

### Step-by-Step Commands
1. **Created a branch and updated Line 1 of `app.txt`:**
   ```bash
   git checkout -b fix/update-version
   echo "Version 2.0: Feature Branch Update" > app.txt
   git add app.txt
   git commit -m "Update app version on feature branch"
   ```
2. **Switched to `main` and updated the exact same line:**
   ```bash
   git checkout main
   echo "Version 2.0: Main Branch Hotfix" > app.txt
   git add app.txt
   git commit -m "Update app version on main"
   ```
3. **Triggered the conflict:**
   ```bash
   git merge fix/update-version
   ```
4. **Resolved the conflict in VS Code:**
   * Removed Git's conflict markers (`<<<<<<< HEAD`, `=======`, `>>>>>>> fix/update-version`) and replaced them with the clean final line (`Version 2.0: Combined Release`).
5. **Completed the merge and deleted the branch:**
   ```bash
   git add app.txt
   git commit -m "Resolve merge conflict in app.txt"
   git branch -d fix/update-version
   git push origin main
   ```

---

## Exercise 3: Recovering a "Lost" Commit with `git reflog`

### What Happened & Why
Destructive commands like `git reset --hard` remove commits from `git log`, but Git keeps a local history of every movement of `HEAD` in **`git reflog`**, allowing lost commits to be recovered.

### Step-by-Step Commands
1. **Created an important commit:**
   ```bash
   echo "Critical Feature: Payment Gateway" >> app.txt
   git add app.txt
   git commit -m "Add critical payment gateway feature"
   ```
2. **Accidentally wiped out the commit:**
   ```bash
   git reset --hard HEAD~1
   ```
3. **Located the lost commit hash using `git reflog`:**
   ```bash
   git reflog
   ```
   * Found the commit entry right below the reset (`HEAD@{1}: commit: Add critical payment gateway feature`) and copied its 7-character commit hash.
4. **Restored the commit and pushed to GitHub:**
   ```bash
   git reset --hard <commit-hash>
   git push origin main
   ```
