# Git Feature-Branch Workflow Lab — Quick Reference

## 1. Install Git (Windows)
Download from [git-scm.com/install/windows](https://git-scm.com/install/windows) (accept defaults) or run via WinGet, then reopen CMD and verify:
```cmd
winget install --id Git.Git -e --source winget
git --version
```

## 2. Lab Workflow Commands

1. **Configure Git Identity:**
   ```cmd
   git config --global user.name "Your Name"
   git config --global user.email "your@email.com"
   git config --list
   ```
2. **Clone Repository & Enter Directory:**
   ```cmd
   git clone https://github.com/USERNAME/sample.git
   cd sample
   ```
3. **Check Active Branch:**
   ```cmd
   git branch
   ```
4. **Create & Switch to Feature Branch:**
   ```cmd
   git checkout -b feature/login
   git branch
   ```
5. **Create & Verify File (Windows CMD):**
   ```cmd
   echo Sample data > sample.txt
   type sample.txt
   ```
6. **Check Working Directory Status:**
   ```cmd
   git status
   ```
7. **Stage, Commit & View Log:**
   ```cmd
   git add sample.txt
   git commit -m "Add sample.txt"
   git log --oneline
   ```
8. **Push Feature Branch to GitHub:**
   ```cmd
   git push -u origin feature/login
   ```
9. **Switch to `main` & Pull Updates:**
   ```cmd
   git checkout main
   git pull origin main
   git log --oneline
   ```
10. **Delete Feature Branch (Local & Remote) & Verify:**
    ```cmd
    git branch -d feature/login
    git push origin --delete feature/login
    git branch -a
    ```
