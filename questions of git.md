# Basic Git Interview Questions

## Git Fundamentals

### 1. What is Git?
Git is a distributed version control system that tracks changes to files and helps people collaborate on projects.

### 2. What is version control?
Version control records changes to files over time. It lets you review history, compare versions, and restore earlier work.

### 3. What is the difference between Git and GitHub?
Git is the version control tool that runs on your computer. GitHub is an online service for hosting Git repositories and collaborating on them.

### 4. What is a repository?
A repository (or repo) is a project directory whose files and change history are tracked by Git.

### 5. What is a commit?
A commit is a saved snapshot of tracked changes. Each commit has a message describing the changes.

## Common Commands

### 6. How do you create a new Git repository?
Run `git init` in the project directory.

### 7. How do you check the status of your working directory?
Run `git status`. It shows changed, staged, and untracked files.

### 8. How do you stage changes?
Run `git add <file>` to stage one file, or `git add .` to stage changes in the current directory.

### 9. How do you create a commit?
Stage the changes, then run `git commit -m "Describe the change"`.

### 10. How do you view commit history?
Run `git log`. Use `git log --oneline` for a compact list.

## Branches and Collaboration

### 11. What is a branch?
A branch is an independent line of development. It lets you work on a change without altering another branch.

### 12. How do you create and switch to a branch?
Run `git switch -c <branch-name>`. To switch to an existing branch, run `git switch <branch-name>`.

### 13. What does `git merge` do?
It combines changes from one branch into the currently checked-out branch.

### 14. What is a merge conflict?
A merge conflict happens when Git cannot automatically combine changes, often because the same part of a file was changed in different branches. Edit the conflicted file to resolve it, then stage and commit the resolution.

### 15. What do `git clone`, `git pull`, and `git push` do?
- `git clone <url>` copies a remote repository to your computer.
- `git pull` fetches remote changes and integrates them into the current branch.
- `git push` sends your local commits to a remote repository.

## Working with Changes

### 16. What is the difference between `git fetch` and `git pull`?
`git fetch` downloads remote updates without integrating them into your current branch. `git pull` downloads updates and integrates them.

### 17. What is the difference between the working directory, staging area, and repository?
- **Working directory:** Your current files and edits.
- **Staging area:** Changes selected for the next commit.
- **Repository:** The committed project history.

### 18. How can you discard unstaged changes in a file?
Run `git restore <file>`. This discards the file's unstaged edits, so check that you do not need them first.

### 19. What is `.gitignore`?
`.gitignore` is a file listing files or folders Git should ignore, such as generated files, local settings, or build output.

### 20. What makes a good commit message?
A good commit message is short, clear, and describes the purpose of the change, for example: `Fix login validation`.