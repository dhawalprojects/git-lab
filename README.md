# git-lab
git-lab
# Git Feature-Branch Workflow Lab — Commands & Steps

This guide covers installing Git on Windows and completing the full Git feature-branch lifecycle from initial configuration to cleanup.

---

## Part 1: Install Git on Windows

### Step 1: Download & Install Git
* **Option A (Installer):** Download Git for Windows from [git-scm.com/install/windows](https://git-scm.com/install/windows), run the `.exe` installer, and accept the recommended defaults.
* **Option B (Command Prompt / PowerShell via WinGet):**
  ```cmd
  winget install --id Git.Git -e --source winget
  ```

### Step 2: Verify Installation
Close any existing terminal windows, open a fresh **Command Prompt**, and run:
```cmd
git --version
```

---

## Part 2: Git Feature-Branch Workflow

### Step 1: Configure Git Identity
Set your global username and email, then verify your configuration:
```cmd
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --list
```

### Step 2: Clone the Remote Repository
Create a repository on GitHub (e.g., `sample`), clone it to your local machine, and move into the project directory:
```cmd
git clone https://github.com/USERNAME/sample.git
cd sample
```
*(Note: Ensure the remote repository already has at least an initial commit or README so the `main` branch exists.)*

### Step 3: Check the Current Branch
List all local branches and see which one is currently active:
```cmd
git branch
```

### Step 4: Create and Switch to a Feature Branch
Create a new branch named `feature/login`, switch to it, and verify:
```cmd
git checkout -b feature/login
git branch
```

### Step 5: Create a Sample File
In Windows Command Prompt, create `sample.txt` with content and verify its contents:
```cmd
echo Sample data > sample.txt
type sample.txt
```

### Step 6: Check Working Directory Status
Confirm that Git detects the newly created untracked file:
```cmd
git status
```

### Step 7: Stage, Commit, and View History
Stage the file, commit it with a descriptive message, and inspect the commit log:
```cmd
git add sample.txt
git commit -m "Add sample.txt"
git log --oneline
```

### Step 8: Push the Feature Branch to GitHub
Push `feature/login` to the remote repository and link it for tracking:
```cmd
git push -u origin feature/login
```

### Step 9: Update the Local `main` Branch
Switch back to `main`, pull the latest changes from GitHub, and verify the log:
```cmd
git checkout main
git pull origin main
git log --oneline
```

### Step 10: Delete the Feature Branch (Cleanup)
Delete `feature/login` both locally and on GitHub once it is no longer needed:
```cmd
git branch -d feature/login
git push origin --delete feature/login
```

Verify that only `main` remains:
```cmd
git branch -a
```
