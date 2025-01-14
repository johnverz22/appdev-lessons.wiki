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
   git config --local user.name "Your Name"
   git config --local user.email "youremail@example.com"
   ```
2. Verify your settings:
   ```bash
   git config --list
   ```

---

## Part 1: Initialize a Local Repository and Add a Remote

### Step 1: Initialize a Git Repository Locally
1. Open your project folder in VS Code.
2. Open the integrated terminal in VS Code (`Ctrl+`` or View > Terminal`).
3. Run the following command to initialize a Git repository in your project folder:
   ```bash
   git init
   ```
   - This creates a `.git` folder, marking the directory as a Git repository.

---

### Step 2: Configure Git Locally
1. Set up your username and email for this repository:
   ```bash
   git config --local user.name "Your Name"
   git config --local user.email "youremail@example.com"
   ```
2. Verify the local configuration:
   ```bash
   git config --list --local
   ```

---

### Step 3: Rename the Default Branch to `main`
1. Check the current branch name:
   ```bash
   git branch
   ```
   - By default, the branch may be called `master` or something else.

2. Rename the branch to `main`:
   ```bash
   git branch -m main
   ```

3. Verify the rename:
   ```bash
   git branch
   ```

---

### Step 4: Create a Repository on GitHub
1. Log in to your GitHub account.
2. Click the **+** icon (top-right corner) and select **New repository**.
3. Fill in the repository name and set it to **Public**.
4. Do not initialize with a README, `.gitignore`, or license (this avoids conflicts with your local repository).
5. Click **Create repository**.

---

### Step 5: Add the Remote Repository
1. Copy the **HTTPS URL** of the repository from GitHub.
   Example: `https://github.com/username/repository.git`
2. Link the local repository to the remote:
   ```bash
   git remote add origin https://github.com/username/repository.git
   ```
3. Verify the remote:
   ```bash
   git remote -v
   ```

---

### Step 6: Push Your Code to GitHub
1. Stage and commit your changes:
   ```bash
   git add .
   git commit -m "Initial commit"
   ```
2. Push the changes to GitHub, setting the upstream to the `main` branch:
   ```bash
   git push -u origin main
   ```

---

## Part 2: Cloning an Existing Repository

### Step 1: Clone the Repository
1. Copy the **HTTPS URL** of the repository from GitHub.
   Example: `https://github.com/username/repository.git`
2. Open the terminal and navigate to the folder where you want to clone the repository.
3. Run the following command:
   ```bash
   git clone https://github.com/username/repository.git
   ```
4. Open the cloned repository in VS Code:
   ```bash
   code repository
   ```

---

### Step 2: Set Up Git Locally
1. Configure your local username and email for this repository:
   ```bash
   git config --local user.name "Your Name"
   git config --local user.email "youremail@example.com"
   ```

---

### Summary: Developer Workflow Overview

1. **Initialize or Clone**: Start by initializing a local repository or cloning an existing one.
2. **Rename Branch**: Set your default branch to `main` for consistency.
3. **Add Remote**: Link your local repository to GitHub for syncing.
4. **Track Changes**: Use `git add`, `git commit`, and `git push` to manage your code.
5. **Collaborate**: Pull updates and resolve conflicts as needed.