# Developer Guide to Git and GitHub with VS Code and Command Line

This guide is a beginner-friendly introduction to using Git and GitHub with **Visual Studio Code (VS Code)** and the **command line**. It covers installation, setup, and common workflows to help developers track changes and collaborate effectively.

---

## Introduction to Git and GitHub

### What is Git?
- **Git** is a distributed version control system that helps developers track and manage changes to their code.
- It enables collaboration by allowing multiple contributors to work on the same project without overwriting each other's work.

### What is GitHub?
- **GitHub** is a cloud-based platform for hosting and managing Git repositories.
- It provides additional tools like issue tracking, pull requests, and project management.

---

## Lesson 1: Setting Up Git and GitHub in VS Code

### Prerequisites
1. **Install Git**:
   - Download and install Git from [git-scm.com](https://git-scm.com/downloads).
   - Run `git --version` in the terminal to verify the installation.
2. **Install VS Code**:
   - Download and install VS Code from [code.visualstudio.com](https://code.visualstudio.com/).

---

### Step 1: Configure Git
1. Open a terminal and run the following commands to set your name and email (used for Git commits):
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "youremail@example.com"
   ```
2. Verify your settings:
   ```bash
   git config --list
   ```

---

### Step 2: Connect to GitHub
1. **Create a GitHub Account**:
   - Sign up at [github.com](https://github.com/).
2. **Generate an SSH Key**:
   - Run the following to generate an SSH key:
     ```bash
     ssh-keygen -t ed25519 -C "youremail@example.com"
     ```
   - Copy the public key to GitHub:
     ```bash
     cat ~/.ssh/id_ed25519.pub
     ```
   - Go to your GitHub account > Settings > SSH and GPG keys > New SSH key. Paste the key and save.

---

### Step 3: Set Up Git in VS Code
1. **Install Git Extension**:
   - Open VS Code and go to the Extensions view (`Ctrl+Shift+X`).
   - Search for "Git" and install the built-in Git tools.
2. **Enable Git in Your Project**:
   - Open your project folder in VS Code.
   - Initialize a Git repository:
     ```bash
     git init
     ```

---

## Lesson 2: Common Developer Workflow

### Step 1: Clone a GitHub Repository
1. Open a terminal and navigate to the folder where you want to clone the repository.
2. Use the following command to clone:
   ```bash
   git clone git@github.com:username/repository.git
   ```
3. Open the cloned folder in VS Code:
   ```bash
   code repository
   ```

---

### Step 2: Track Changes Locally
1. **Check File Status**:
   ```bash
   git status
   ```
2. **Stage Changes**:
   - Add all changes:
     ```bash
     git add .
     ```
   - Or add specific files:
     ```bash
     git add filename
     ```
3. **Commit Changes**:
   ```bash
   git commit -m "Your commit message"
   ```

---

### Step 3: Push Changes to GitHub
1. **Add a Remote** (if not already set):
   ```bash
   git remote add origin git@github.com:username/repository.git
   ```
2. **Push Changes**:
   ```bash
   git push origin main
   ```

---

### Step 4: Pull Updates from GitHub
1. **Fetch and Merge Changes**:
   ```bash
   git pull origin main
   ```

---

### Step 5: Resolve Merge Conflicts
1. Open the conflicting files in VS Code.
2. Look for conflict markers (`<<<<<`, `>>>>>`) and manually resolve them.
3. Mark the conflicts as resolved:
   ```bash
   git add resolvedfile
   ```
4. Commit the resolution:
   ```bash
   git commit -m "Resolved merge conflict"
   ```

---

### Step 6: View Git History
- Use the following to see a list of commits:
  ```bash
  git log
  ```
- For a one-line summary:
  ```bash
  git log --oneline
  ```

---

## Summary: Developer Workflow Overview

1. **Clone**: Start working on a project by cloning the repository.
2. **Branch** (Optional): Create a new branch for your feature or fix.
   ```bash
   git branch branch-name
   git checkout branch-name
   ```
3. **Track Changes**: Use `git add` and `git commit` to track your progress.
4. **Push**: Upload your changes to GitHub.
5. **Pull**: Stay updated with changes from others.
6. **Merge**: Integrate changes from branches or resolve conflicts.
