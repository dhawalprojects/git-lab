# Lab 2: Git, GitHub, GitLab & CI/CD Commands

## 1. Verify Git & Set Identity
```cmd
git --version
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --list
```

## 2. Clone GitHub Repo & Initialize `main`
Create a public GitHub repo (`devops_cad_lab2`), then run:
```cmd
cd C:\Users\Siddhu
git clone [https://github.com/YOUR_GITHUB_USERNAME/devops_cad_lab2.git](https://github.com/YOUR_GITHUB_USERNAME/devops_cad_lab2.git)
cd devops_cad_lab2
echo # devops_cad_lab2 > README.md
git branch -M main
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

## 3. Create `development` Branch & Add `index.html`
```cmd
git checkout -b development
notepad index.html
git status
git add index.html
git commit -m "Add initial HTML page"
git push -u origin development
```

## 4. Feature Branch & GitHub Pull Request (`feature/about-page`)
```cmd
git checkout -b feature/about-page
notepad about.html
git add about.html
git commit -m "Add about page"
git push -u origin feature/about-page
```
* **GitHub UI:** Open a Pull Request (`base: development` <- `compare: feature/about-page`) and click **Merge pull request**.
```cmd
git checkout development
git pull origin development
```

## 5. Fork Classmate's Repo & Submit PR (`feature/student-info`)
* **GitHub UI:** Fork a classmate's repository (include all branches).
```cmd
cd C:\Users\Siddhu
git clone [https://github.com/YOUR_GITHUB_USERNAME/FORKED_REPO_NAME.git](https://github.com/YOUR_GITHUB_USERNAME/FORKED_REPO_NAME.git) devops-fork
cd devops-fork
git branch -a
git checkout development
git checkout -b feature/student-info
notepad student.txt
git add student.txt
git commit -m "Add student information"
git push -u origin feature/student-info
```
* **GitHub UI:** Open a PR from your fork's `feature/student-info` to the original repo's `development` branch.

## 6. GitHub Actions CI (`.github/workflows/ci.yml`)
```cmd
cd C:\Users\Siddhu\devops_cad_lab2
git checkout development
mkdir .github\workflows
notepad .github\workflows\ci.yml
```
Paste into `.github\workflows\ci.yml`:
```yaml
name: DevOps CI

on:
  push:
    branches: [main, development]
  pull_request:
    branches: [main, development]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      - name: Check Git version
        run: git --version
      - name: Verify index.html exists
        run: test -f index.html && echo "index.html found"
```
Commit and push:
```cmd
git add .github\workflows\ci.yml
git commit -m "Add GitHub Actions CI"
git push origin development
```
* **GitHub UI:** Check the **Actions** tab to confirm the run passes.

## 7. Add GitLab Remote & Push `development`
* **GitLab UI:** Create a blank project named `devops-gitlab-lab` (unchecked README).
```cmd
git remote add gitlab [https://gitlab.com/YOUR_GITLAB_USERNAME_OR_GROUP/devops-gitlab-lab.git](https://gitlab.com/YOUR_GITLAB_USERNAME_OR_GROUP/devops-gitlab-lab.git)
git remote -v
git checkout development
git push gitlab development
```

## 8. GitLab Feature Branch & Merge Request (`feature/gitlab-page`)
```cmd
git checkout -b feature/gitlab-page
notepad gitlab.html
git add gitlab.html
git commit -m "Add GitLab page"
git push -u gitlab feature/gitlab-page
```
* **GitLab UI:** Open a Merge Request (`feature/gitlab-page` -> `development`) and click **Merge**.
```cmd
git checkout development
git pull gitlab development
```

## 9. GitLab CI/CD (`.gitlab-ci.yml`)
```cmd
notepad .gitlab-ci.yml
```
Paste into `.gitlab-ci.yml`:
```yaml
stages:
  - test

test_application:
  stage: test
  image: ubuntu:latest
  script:
    - echo "Running GitLab CI..."
    - test -f index.html
    - echo "All tests passed!"
```
Commit and push:
```cmd
git add .gitlab-ci.yml
git commit -m "Add GitLab CI pipeline"
git push gitlab development
```
* **GitLab UI:** Go to **Build > Pipelines** (complete account identity verification if prompted) and verify `test_application` passes.
````[cite: 2]
