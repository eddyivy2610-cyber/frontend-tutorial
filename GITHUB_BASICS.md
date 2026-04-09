# Introduction to Git and GitHub

GitHub is the world's most popular platform for hosting and collaborating on code. To understand GitHub, you first need to understand **Git**.

## 1. What is Git?
**Git** is a "Version Control System." Think of it as a super-powered "Save" button that remembers every version of your files.
- **Local**: Git runs on your own computer.
- **History**: It tracks *who* changed *what* and *when*.

## 2. What is GitHub?
**GitHub** is a website that hosts Git repositories in the "cloud." It adds social and collaboration features on top of Git.
- **Remote**: Your code is stored on GitHub's servers, accessible from anywhere.
- **Collaboration**: Thousands of developers can work on the same project together.

## 3. Key Concepts
| Term | Analogy | Description |
| :--- | :--- | :--- |
| **Repository (Repo)** | A Project Folder | The container for all your project files and their history. |
| **Commit** | A Save Point | A snapshot of your files at a specific moment in time. |
| **Branch** | A Parallel Reality | A way to work on new features without affecting the "main" version of the code. |
| **Main (or Master)** | The Source of Truth | The primary branch where the "official" version of the code lives. |

## 4. The Basic Local Workflow
To get your code into Git's memory, you usually follow these two steps locally:

1.  **Stage (Add)**: `git add .`
    - "Get these files ready to be saved."
2.  **Commit**: `git commit -m "Add new feature"`
    - "Save a snapshot of the staged files with a descriptive message."

## 5. Working with Branches
Branches allow you to develop features or fix bugs in a safe, isolated "parallel reality."

- **Create a Branch**: `git branch feature-name`
- **Switch to a Branch**: `git checkout feature-name`
- **Short-cut (Create & Switch)**: `git checkout -b feature-name`
- **Merge a Branch**: Once your work is done, you "merge" it back into `main`.
    1.  Switch to main: `git checkout main`
    2.  Merge: `git merge feature-name`

## 6. Remote Repositories (Managing GitHub Connections)
Your local computer needs to know *where* on GitHub to send the code.

- **Check remotes**: `git remote -v`
- **Add a remote**: `git remote add origin https://github.com/user/repo.git`
- **Pushing**: `git push origin main` (Sends local code to the `origin` server)
- **Pulling**: `git pull origin main` (Downloads the latest code from the server)

## 7. Starting with Someone Else's Code
- **Cloning**: Downloading an existing repository from GitHub to your computer.
    - Command: `git clone https://github.com/user/repo.git`
- **Forking**: Clicking the "Fork" button on GitHub to create your own personal copy of someone else's project *under your own GitHub account*. This is common for contributing to open source.

## 8. Collaboration: Pull Requests (PRs)
A **Pull Request** is a social feature on GitHub. 
1.  You work on a **Branch** or a **Fork**.
2.  You **Push** your changes to your remote.
3.  On GitHub, you click **"New Pull Request"** to ask the project owner to review and "pull" your changes into their official `main` branch.

## 9. Merging & Conflict Resolution
When two people change the same part of the same file, Git might not know which version to keep. This is a **Merge Conflict**.
- Git will mark the file with `<<<<<<< HEAD` and `>>>>>>> branch-name`.
- You must manually edit the file to choose the best version, then `add` and `commit` to finish the merge.

---

### Why use Git/GitHub?
- **Safety**: You can always go back to an older version if you break something.
- **Collaboration**: Multiple people can work on the same file without overwriting each other.
- **Showcase**: Your GitHub profile acts as a portfolio for your work.
