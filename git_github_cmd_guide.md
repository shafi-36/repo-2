# Git & GitHub Quick Reference Guide (Windows CMD)

This guide explains the `-u` and `-m` flags, how to connect a local folder to a GitHub repository for the first time, and how to save and upload future file changes using Windows Command Prompt.

---

## 1. Understanding `-m` and `-u` (and `-M`)

Git uses short flags (switches) to modify how commands behave. Mixing up `-m` and `-u` is a common mistake because each flag belongs to a specific command.

### `-m` (Message) — Used with `git commit`
* **Full name:** `--message`
* **Purpose:** Attaches a short, human-readable description explaining what you changed in that snapshot.
* **Example:**
  ```cmd
  git commit -m "Add empty notes file"
  ```
* **Important:** Do **not** use `-m` with `git push`. `git push` does not take a commit message.

### `-u` (Set Upstream) — Used with `git push`
* **Full name:** `--set-upstream`
* **Purpose:** Links your local branch (e.g., `main`) to the remote branch on GitHub (`origin/main`). You only need `-u` the **first time** you push a branch. After that, Git remembers the connection, and you can simply type `git push`.
* **Example:**
  ```cmd
  git push -u origin main
  ```

### Bonus: `-M` (Move / Force Rename) — Used with `git branch`
* **Full name:** `--move --force`
* **Purpose:** Renames your current local branch to `main` so it matches GitHub's default branch name.
* **Example:**
  ```cmd
  git branch -M main
  ```

---

## 2. First-Time Setup: Connecting a Local Folder to GitHub

Follow these steps when connecting a new folder on your computer to a GitHub repository for the first time.

### Step 1: One-Time Global Identity Setup
If you haven't configured your name and email on your PC yet, run:
```cmd
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

### Step 2: Initialize Your Local Folder and Create a File
Navigate to your project folder in Command Prompt and run:
```cmd
git init
type nul > example.txt
git add example.txt
git commit -m "Initial commit with empty file"
git branch -M main
```

### Step 3: Link to GitHub and Push
Copy your repository's HTTPS URL from GitHub (for example, `https://github.com/username/repo-name.git`) and run:
```cmd
git remote add origin https://github.com/username/repo-name.git
git push -u origin main
```

> **Tip if your GitHub repo already has a `README.md`:**  
> If GitHub rejects the first push because the online repo already contains a file (such as `README.md`), pull and merge it first, then push:
> ```cmd
> git pull origin main --allow-unrelated-histories
> git push -u origin main
> ```

---

## 3. Daily Workflow: Updating and Committing Changes

Once your folder is connected to GitHub, you do **not** need to run `git init`, `git remote add`, or `-u` again. Whenever you edit files or add new ones, repeat these three commands:

### Step 1: Stage Your Changes
Tell Git which modified or new files you want to include in the next snapshot:
```cmd
git add .
```
*(Use `git add filename.txt` to stage a single file, or `git add .` to stage all changed files in the folder.)*

### Step 2: Commit (Save a Local Snapshot)
Save the staged changes to your local Git history with a clear message:
```cmd
git commit -m "Describe the changes you made"
```

### Step 3: Push to GitHub
Upload your new commit to GitHub:
```cmd
git push
```

---

## 4. Helpful Troubleshooting Commands

| Command | What It Does |
| :--- | :--- |
| `git status` | Shows which files are modified, staged, or untracked. |
| `git log --oneline` | Displays a compact history of all saved commits. |
| `git remote -v` | Displays the GitHub URL currently linked to your folder. |
| `git remote remove origin` | Removes an incorrect remote link so you can add the right one. |
`pull request is used to update the local folder about the deletion of any file in the github website itself...`
## to rename and delete u can access  through the website and u can deletion and rename can  can be performed from cmd as given below
## DELETION OF A FILE
>to delete the file through cmd...
##
`1. git rm filename.txt`
##
`2. git commit -m "Delete filename.txt"`
##
`3. git push \\ DON'T FORGET TO PUSH WHEN ANY CHANGES DONE...`
## RENAMING a REPO or a FILE
> through cmd...
##
`1. git mv old-name.txt new-name.txt`
##
`2. git commit -m "renamed..."`
##
`3. git push`
