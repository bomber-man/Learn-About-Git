# Complete Guide to Git, GitHub, and GitLab

**A Comprehensive Practical Guide: Beginner to Advanced**

---

# Table of Contents

1. Introduction to Version Control
2. What Is Git?
3. Git Architecture
4. Git Installation and Configuration
5. Understanding Git Terminology
6. Git Repository
7. Git Basic Commands
8. Git File Lifecycle
9. Git Branching
10. Git Merging
11. Git Rebase
12. Git Stash
13. Git Log and History
14. Undoing Changes in Git
15. Git Reset vs Revert vs Restore
16. Git Cherry-Pick
17. Git Tags
18. Git Remote Repositories
19. Git Fetch vs Pull
20. Git Push
21. Git Merge Conflicts
22. Git Ignore
23. Git Aliases
24. Git Hooks
25. Git Submodules
26. Git Worktrees
27. Git Advanced Commands
28. Git Workflows
29. What Is GitHub?
30. GitHub Features
31. Creating a GitHub Repository
32. Connecting Local Git to GitHub
33. GitHub Forking
34. GitHub Pull Requests
35. GitHub Issues
36. GitHub Projects
37. GitHub Actions
38. GitHub Actions CI/CD
39. GitHub Releases
40. GitHub Packages
41. GitHub Security Features
42. GitHub Pages
43. GitHub Codespaces
44. What Is GitLab?
45. GitLab Features
46. GitLab Architecture
47. GitLab Projects and Groups
48. GitLab Merge Requests
49. GitLab Issues
50. GitLab CI/CD
51. GitLab Runners
52. GitLab Pipelines
53. GitLab Variables and Secrets
54. GitLab Environments
55. GitLab Container Registry
56. GitLab Security and DevSecOps
57. GitHub vs GitLab
58. Git Commands Cheat Sheet
59. Common Git Errors and Solutions
60. Best Practices
61. Real-World Developer Workflow
62. Interview Questions and Answers
63. Glossary

---

# 1. Introduction to Version Control

## What Is Version Control?

Version Control is a system that tracks changes made to files over time.

It allows developers to:

- Track code changes.
- Maintain different versions of a project.
- Collaborate with multiple developers.
- Restore previous versions.
- Identify who changed a particular line.
- Compare different versions of code.
- Work on multiple features simultaneously.

### Example Without Version Control

Suppose you are developing an application.

You create these files:

```text
project_v1
project_v2
project_v2_final
project_v2_final_latest
project_v2_final_latest_updated
```

This becomes difficult to manage.

### Example With Version Control

Git maintains the complete history of changes in a repository.

```text
Project
  |
  |-- Commit 1: Initial application
  |
  |-- Commit 2: Added login functionality
  |
  |-- Commit 3: Fixed login bug
  |
  |-- Commit 4: Added registration
```

You can inspect or restore previous versions.

## Types of Version Control Systems

### 1. Local Version Control

Changes are maintained on a local computer.

### 2. Centralized Version Control

A central server stores the project history.

Examples:

- SVN
- CVS

### 3. Distributed Version Control

Every developer can have a complete repository history locally.

Examples:

- Git
- Mercurial

Git is a distributed version control system.

---

# 2. What Is Git?

Git is a free, open-source, distributed version control system.

It was originally created by Linus Torvalds in 2005.

Git is used to manage source code and track changes throughout software development.

## Why Do We Use Git?

1. Version management.
2. Team collaboration.
3. Code history tracking.
4. Branch management.
5. Backup and recovery.
6. Parallel development.
7. Code review.
8. Integration with CI/CD tools.

## Important Git Characteristics

- Distributed architecture.
- Fast performance.
- Branching and merging.
- Data integrity.
- Offline operations.
- Commit history.
- Support for large projects.

## Is Git a Programming Language?

No.

Git is a version control tool.

It is not a programming language or hosting platform.

---

# 3. Git Architecture

Git primarily works with four important areas.

```text
+----------------------+
|     Working Tree     |
|                      |
|  Files being edited  |
+----------------------+
           |
           | git add
           v
+----------------------+
|      Staging Area    |
|                      |
| Changes prepared for |
|       commit         |
+----------------------+
           |
           | git commit
           v
+----------------------+
|     Local Repository |
|                      |
|   Commit history     |
+----------------------+
           |
           | git push
           v
+----------------------+
|     Remote Repository|
|                      |
| GitHub / GitLab      |
+----------------------+
```

## 3.1 Working Directory

The working directory is where you create, modify, and delete files.

Example:

```bash
touch index.html
```

## 3.2 Staging Area

The staging area contains changes selected for the next commit.

Command:

```bash
git add index.html
```

## 3.3 Local Repository

The local repository stores commits and project history.

Command:

```bash
git commit -m "Added homepage"
```

## 3.4 Remote Repository

A remote repository is a repository hosted on another system or server.

Examples:

- GitHub
- GitLab
- Bitbucket

Command:

```bash
git push origin main
```

---

# 4. Git Installation and Configuration

## Windows

Download Git from:

https://git-scm.com/downloads/win

Install it using the installation wizard.

Verify installation:

```bash
git --version
```

## Linux Ubuntu/Debian

```bash
sudo apt update
sudo apt install git -y
```

Verify:

```bash
git --version
```

## macOS

Using Homebrew:

```bash
brew install git
```

## Configure Git Username

```bash
git config --global user.name "Your Name"
```

## Configure Git Email

```bash
git config --global user.email "your-email@example.com"
```

## Check Configuration

```bash
git config --list
```

## View a Particular Configuration

```bash
git config user.name
git config user.email
```

## Configuration Levels

| Level | Scope |
|---|---|
| --system | All users on the system |
| --global | Current operating-system user |
| --local | Current repository |

Example:

```bash
git config --local user.name "Project Developer"
```

Local configuration overrides global configuration.

---

# 5. Understanding Git Terminology

| Term | Meaning |
|---|---|
| Repository | Project managed by Git |
| Commit | Saved snapshot of changes |
| Branch | Independent development line |
| Main | Common default branch |
| Staging | Preparing changes for commit |
| HEAD | Reference to the current checkout |
| Remote | Reference to another repository |
| Origin | Conventional name for the default remote |
| Clone | Copying a repository |
| Fork | Server-side copy of another repository |
| Merge | Combining branches |
| Rebase | Reapplying commits onto another base |
| Fetch | Downloading remote references and objects |
| Pull | Fetching and integrating remote changes |
| Push | Uploading local commits |
| Tag | Named reference to a specific commit |
| Conflict | Changes that Git cannot automatically reconcile |
| Upstream | A branch or repository used as a tracking source |
| Stash | Temporarily storing uncommitted changes |

---

# 6. Git Repository

A Git repository is a project directory whose history and changes are tracked by Git.

## Initialize a Repository

```bash
mkdir my-project
cd my-project
git init
```

This creates a hidden `.git` directory.

## Check Repository Status

```bash
git status
```

## Clone an Existing Repository

```bash
git clone https://github.com/username/project.git
```

## Clone Into a Specific Folder

```bash
git clone https://github.com/username/project.git my-folder
```

## Clone a Particular Branch

```bash
git clone -b development https://github.com/username/project.git
```

## View Repository Information

```bash
git remote -v
git branch
git log
```

---

# 7. Git Basic Commands

## Create a File

```bash
touch index.html
```

## Check Status

```bash
git status
```

## Add a Particular File

```bash
git add index.html
```

## Add All Changes

```bash
git add .
```

Another option:

```bash
git add -A
```

## Commit Changes

```bash
git commit -m "Initial commit"
```

## View Changes Before Staging

```bash
git diff
```

## View Staged Changes

```bash
git diff --staged
```

## View Commit History

```bash
git log
```

## Compact Commit History

```bash
git log --oneline
```

## Push Changes

```bash
git push origin main
```

---

# 8. Git File Lifecycle

Git generally tracks four file states:

1. Untracked
2. Modified
3. Staged
4. Committed

```text
        Create file
             |
             v
         Untracked
             |
             | git add
             v
          Staged
             |
             | git commit
             v
         Committed
             |
             | Edit file
             v
          Modified
             |
             | git add
             v
          Staged
```

## Example

```bash
echo "Hello Git" > index.html

git status

git add index.html

git status

git commit -m "Added index page"

git status
```

---

# 9. Git Branching

A branch is an independent development line.

Branches allow developers to work on different features without directly modifying the main development branch.

## Why Use Branches?

- Feature development.
- Bug fixes.
- Testing.
- Experimental changes.
- Parallel development.
- Release preparation.

## View Branches

```bash
git branch
```

## Create a Branch

```bash
git branch feature-login
```

## Switch Branch

```bash
git switch feature-login
```

## Create and Switch in One Command

```bash
git switch -c feature-login
```

Older equivalent:

```bash
git checkout -b feature-login
```

## Rename a Branch

```bash
git branch -m old-name new-name
```

## Delete a Branch

```bash
git branch -d feature-login
```

Force delete:

```bash
git branch -D feature-login
```

## List All Local and Remote Branches

```bash
git branch -a
```

## List Remote Branches

```bash
git branch -r
```

---

# 10. Git Merging

Merging combines changes from one branch into another.

Example:

```text
main
 |
 A ---- B ---- C
        \
         D ---- E
         feature
```

To merge the feature branch into main:

```bash
git switch main

git merge feature
```

## Types of Merge

### 1. Fast-Forward Merge

Git moves the target branch reference forward when there is no divergent history.

```bash
git merge feature
```

### 2. Three-Way Merge

Git creates a merge commit when branches have diverged and the merge requires combining their histories.

### 3. Squash Merge

Combines the changes from a branch into one staged change set.

```bash
git merge --squash feature
git commit -m "Added feature"
```

## Abort a Merge

```bash
git merge --abort
```

---

# 11. Git Rebase

Rebase moves or reapplies commits onto another base commit.

Example:

Before rebase:

```text
A---B---C main
     \
      D---E feature
```

After rebasing feature onto main:

```text
A---B---C main
         \
          D'---E' feature
```

## Rebase Command

```bash
git switch feature

git rebase main
```

## Interactive Rebase

```bash
git rebase -i HEAD~3
```

Interactive rebase supports:

- Pick
- Reword
- Edit
- Squash
- Fixup
- Drop

Example:

```bash
git rebase -i HEAD~3
```

## Abort Rebase

```bash
git rebase --abort
```

## Continue Rebase

```bash
git rebase --continue
```

**Important:** Avoid rebasing commits that other developers are already depending on unless your team has agreed on the workflow. Rebase rewrites commit identities.

---

# 12. Git Stash

Git stash temporarily stores uncommitted changes.

It is useful when you need to switch branches without committing unfinished work.

## Save Changes

```bash
git stash
```

## Save With a Description

```bash
git stash push -m "Work in progress"
```

## View Stashes

```bash
git stash list
```

## Apply Latest Stash

```bash
git stash apply
```

## Apply and Remove Latest Stash

```bash
git stash pop
```

## Apply a Particular Stash

```bash
git stash apply stash@{1}
```

## Delete a Stash

```bash
git stash drop stash@{0}
```

## Delete All Stashes

```bash
git stash clear
```

## Include Untracked Files

```bash
git stash push -u
```

---

# 13. Git Log and History

Git provides multiple commands to inspect commit history.

## Full History

```bash
git log
```

## One-Line History

```bash
git log --oneline
```

## Graphical History

```bash
git log --oneline --graph --all
```

## Show Last Three Commits

```bash
git log -3
```

## Show a Particular Commit

```bash
git show <commit-hash>
```

## Show Changes Between Commits

```bash
git diff commit1 commit2
```

## Show History of a File

```bash
git log -- index.html
```

## Show Who Changed Each Line

```bash
git blame index.html
```

## Search Commit Messages

```bash
git log --grep="login"
```

---

# 14. Undoing Changes in Git

Git provides different methods for undoing changes.

## Discard Unstaged Changes in a File

```bash
git restore index.html
```

## Unstage a File

```bash
git restore --staged index.html
```

## Undo the Last Commit but Keep Changes Staged

```bash
git reset --soft HEAD~1
```

## Undo the Last Commit but Keep Changes Unstaged

```bash
git reset HEAD~1
```

## Remove the Last Commit and Its Changes

```bash
git reset --hard HEAD~1
```

**Warning:** `--hard` can permanently discard uncommitted work and should be used carefully.

## Create a New Commit That Reverses an Existing Commit

```bash
git revert <commit-hash>
```

---

# 15. Git Reset vs Revert vs Restore

| Command | Purpose |
|---|---|
| git reset | Moves the current branch reference and optionally changes the index/working tree |
| git revert | Creates a new commit reversing another commit |
| git restore | Restores files in the working tree or staging area |

### Reset Example

```bash
git reset --soft HEAD~1
```

Moves the branch back one commit but keeps the changes staged.

### Revert Example

```bash
git revert HEAD
```

Creates a new commit reversing the latest commit.

### Restore Example

```bash
git restore index.html
```

Restores the file from the index, discarding unstaged changes in that file.

---

# 16. Git Cherry-Pick

Cherry-pick applies the changes introduced by a particular commit to the current branch.

Example:

```bash
git switch main

git cherry-pick abc1234
```

Cherry-pick multiple commits:

```bash
git cherry-pick abc1234 def5678
```

Abort:

```bash
git cherry-pick --abort
```

Continue:

```bash
git cherry-pick --continue
```

Use cases:

- Apply a specific bug fix.
- Move a selected change to a release branch.
- Transfer a commit without merging an entire branch.

---

# 17. Git Tags

Tags identify specific commits.

They are commonly used for software releases.

## Create a Lightweight Tag

```bash
git tag v1.0.0
```

## Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Version 1.0.0"
```

## List Tags

```bash
git tag
```

## Show Tag Information

```bash
git show v1.0.0
```

## Push a Particular Tag

```bash
git push origin v1.0.0
```

## Push All Tags

```bash
git push origin --tags
```

## Delete a Local Tag

```bash
git tag -d v1.0.0
```

## Delete a Remote Tag

```bash
git push origin --delete v1.0.0
```

---

# 18. Git Remote Repositories

A remote is a reference to another Git repository.

Common remote names:

- origin
- upstream
- production

## Add a Remote

```bash
git remote add origin https://github.com/username/project.git
```

## View Remotes

```bash
git remote -v
```

## Change Remote URL

```bash
git remote set-url origin https://github.com/username/new-project.git
```

## Rename a Remote

```bash
git remote rename origin upstream
```

## Remove a Remote

```bash
git remote remove origin
```

## Inspect Remote

```bash
git remote show origin
```

---

# 19. Git Fetch vs Pull

## Git Fetch

Downloads new commits and references from the remote repository without integrating them into the current branch.

```bash
git fetch origin
```

Fetch all remotes:

```bash
git fetch --all
```

## Git Pull

Fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

Pull with rebase:

```bash
git pull --rebase origin main
```

## Difference

| Git Fetch | Git Pull |
|---|---|
| Downloads remote information | Downloads and integrates remote changes |
| Does not modify current branch history by itself | May merge or rebase into current branch |
| Useful for reviewing changes first | Useful for updating the current branch |

Recommended approach:

```bash
git fetch origin

git log HEAD..origin/main --oneline

git merge origin/main
```

---

# 20. Git Push

Push uploads local commits to a remote repository.

## Push a Branch

```bash
git push origin main
```

## First Push With Upstream

```bash
git push -u origin main
```

## Push All Branches

```bash
git push --all origin
```

## Push Tags

```bash
git push --tags
```

## Delete Remote Branch

```bash
git push origin --delete feature-login
```

## Force Push

```bash
git push --force
```

Safer alternative:

```bash
git push --force-with-lease
```

**Warning:** Force pushing can overwrite remote history. Use it only when appropriate and coordinate with your team.

---

# 21. Git Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

Example:

Developer A changes:

```text
Hello World
```

Developer B changes:

```text
Hello Git
```

Git may produce:

```text
<<<<<<< HEAD
Hello World
=======
Hello Git
>>>>>>> feature
```

## How to Resolve Conflicts

Step 1: Check conflict files.

```bash
git status
```

Step 2: Open the conflicting file.

Step 3: Decide which changes to retain or combine.

Step 4: Remove conflict markers.

Step 5: Stage the resolved file.

```bash
git add index.html
```

Step 6: Complete the merge.

```bash
git commit
```

For a rebase conflict:

```bash
git add index.html
git rebase --continue
```

Abort if necessary:

```bash
git merge --abort
```

---

# 22. Git Ignore

The `.gitignore` file specifies intentionally untracked files that Git should ignore.

Create:

```bash
touch .gitignore
```

Example:

```gitignore
# Dependencies
node_modules/

# Environment files
.env
.env.local

# Build files
dist/
build/

# Logs
*.log

# Python
__pycache__/
*.pyc

# IDE
.vscode/
.idea/

# Operating system
.DS_Store
Thumbs.db
```

## Ignore All Files With an Extension

```gitignore
*.log
```

## Ignore a Specific Directory

```gitignore
temp/
```

## Ignore Everything Except a Particular File

```gitignore
logs/*
!logs/important.log
```

## Important

`.gitignore` does not automatically stop tracking files that are already tracked.

To stop tracking a file:

```bash
git rm --cached .env
```

Then commit the change.

Never commit passwords, API keys, private keys, or sensitive credentials.

---

# 23. Git Aliases

Aliases allow you to create shortcuts for frequently used commands.

## Create an Alias

```bash
git config --global alias.st status
```

Now:

```bash
git st
```

## Other Useful Aliases

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.last "log -1 HEAD"
```

Example:

```bash
git last
```

---

# 24. Git Hooks

Git hooks are scripts that execute at particular points in Git operations.

They are stored inside:

```text
.git/hooks/
```

Common hooks:

| Hook | Purpose |
|---|---|
| pre-commit | Before creating a commit |
| prepare-commit-msg | Prepare commit message |
| commit-msg | Validate commit message |
| post-commit | After commit |
| pre-push | Before pushing |
| post-checkout | After checkout |
| post-merge | After merge |

Example use cases:

- Code formatting.
- Linting.
- Running tests.
- Commit message validation.
- Preventing accidental commits.

Hooks are local by default and are not automatically distributed with a normal Git clone.

---

# 25. Git Submodules

Submodules allow one Git repository to include another Git repository as a subdirectory.

## Add a Submodule

```bash
git submodule add https://github.com/example/library.git libs/library
```

## Initialize Submodules

```bash
git submodule init
```

## Update Submodules

```bash
git submodule update
```

## Clone a Repository With Submodules

```bash
git clone --recurse-submodules <repository-url>
```

## Update Submodules to Their Recorded Commits

```bash
git submodule update --init --recursive
```

Submodules are useful when a project depends on another independently versioned Git repository.

---

# 26. Git Worktrees

Git worktrees allow multiple working directories to use the same local repository.

Example:

```bash
git worktree add ../hotfix hotfix
```

List worktrees:

```bash
git worktree list
```

Remove a worktree:

```bash
git worktree remove ../hotfix
```

Useful for working on multiple branches simultaneously without repeatedly switching branches in one directory.

---

# 27. Git Advanced Commands

## Find Untracked Files

```bash
git ls-files --others --exclude-standard
```

## Show Tracked Files

```bash
git ls-files
```

## Compare Two Branches

```bash
git diff main feature
```

## Find Which Commit Introduced a Bug

```bash
git bisect start
git bisect bad
git bisect good <known-good-commit>
```

Test each selected revision and mark it:

```bash
git bisect good
```

or:

```bash
git bisect bad
```

Finish:

```bash
git bisect reset
```

## Clean Untracked Files

Preview:

```bash
git clean -n
```

Remove untracked files:

```bash
git clean -f
```

Remove untracked files and directories:

```bash
git clean -fd
```

Be careful: these commands delete files.

## Check Repository Integrity

```bash
git fsck
```

## Reflog

The reflog records local updates to references such as HEAD and branch tips.

```bash
git reflog
```

It can help recover commits after certain accidental resets or branch movements.

Example:

```bash
git reset --hard HEAD@{1}
```

Use the correct reflog entry for your situation.

---

# 28. Git Workflows

A Git workflow defines how developers collaborate and integrate code.

## 28.1 Feature Branch Workflow

```text
main
 |
 +--- feature-login
 |
 +--- feature-payment
 |
 +--- feature-dashboard
```

Process:

1. Create a feature branch.
2. Develop the feature.
3. Commit changes.
4. Push the branch.
5. Create a pull or merge request.
6. Review code.
7. Merge into main.

Commands:

```bash
git switch main
git pull origin main

git switch -c feature-login

# Make changes

git add .
git commit -m "Add login feature"

git push -u origin feature-login
```

## 28.2 Git Flow

Git Flow uses dedicated branch types:

- main
- develop
- feature/*
- release/*
- hotfix/*

Typical process:

```text
main
  |
develop
  |
feature branches
  |
release branch
  |
main
```

Use it when the project needs structured release management.

## 28.3 Trunk-Based Development

Developers integrate small changes into a shared main branch frequently.

Characteristics:

- Short-lived branches.
- Frequent integration.
- Automated testing.
- Continuous delivery.
- Feature flags when needed.

---

# 29. What Is GitHub?

GitHub is a cloud-based platform for hosting and collaborating on Git repositories.

Website:

https://github.com

GitHub uses Git as its version control foundation.

GitHub provides:

- Repository hosting.
- Pull requests.
- Issues.
- Code reviews.
- GitHub Actions.
- Project management.
- Security tools.
- Package hosting.
- Documentation.
- Collaboration features.

## Git vs GitHub

| Git | GitHub |
|---|---|
| Version control system | Repository hosting and collaboration platform |
| Works locally | Primarily cloud-based service |
| Tracks code history | Hosts Git repositories |
| Command-line tool | Web interface, APIs and integrations |
| Does not require GitHub | Uses Git for repository version control |

---

# 30. GitHub Features

## 30.1 Repositories

Repositories store project files and Git history.

They can be:

- Public
- Private
- Internal (for eligible organizations)

## 30.2 Pull Requests

Pull requests propose changes and allow discussion, review, checks, and merging.

## 30.3 Issues

Issues are used to track:

- Bugs.
- Features.
- Tasks.
- Improvements.
- Discussions.

## 30.4 GitHub Actions

Automates workflows such as:

- Build.
- Test.
- Deploy.
- Release.

## 30.5 GitHub Projects

Project management through boards, tables, and roadmaps.

## 30.6 GitHub Discussions

Community discussions and Q&A.

## 30.7 GitHub Releases

Publish release notes and versioned artifacts.

## 30.8 GitHub Packages

Host software packages and container images.

---

# 31. Creating a GitHub Repository

Step 1: Open:

https://github.com

Step 2: Sign in.

Step 3: Click the New Repository option.

Step 4: Enter repository name.

Example:

```text
my-first-project
```

Step 5: Select visibility.

- Public
- Private

Step 6: Optionally add:

- README
- .gitignore
- License

Step 7: Create repository.

## Connect Existing Local Repository

```bash
git init

git add .

git commit -m "Initial commit"

git branch -M main

git remote add origin https://github.com/username/my-first-project.git

git push -u origin main
```

---

# 32. Connecting Local Git to GitHub

There are two common authentication approaches.

## 32.1 HTTPS

Example:

```bash
git remote add origin https://github.com/username/project.git
```

For Git operations over HTTPS, GitHub generally uses a Personal Access Token or a supported credential manager rather than an account password.

## 32.2 SSH

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Start the SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add your key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Display your public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key in GitHub:

Settings → SSH and GPG keys → New SSH key.

Test connection:

```bash
ssh -T git@github.com
```

Never share your private SSH key.

---

# 33. GitHub Forking

A fork is a server-side copy of another user's repository under your account.

Forking is common in open-source development.

## Fork Workflow

```text
Original Repository
        |
        | Fork
        v
Your GitHub Repository
        |
        | Clone
        v
Local Repository
        |
        | Modify
        v
Push to Your Fork
        |
        | Pull Request
        v
Original Repository
```

## Clone Your Fork

```bash
git clone https://github.com/your-username/project.git
```

## Add Original Repository as Upstream

```bash
git remote add upstream https://github.com/original-owner/project.git
```

## Fetch Original Changes

```bash
git fetch upstream
```

## Update Your Main Branch

```bash
git switch main
git merge upstream/main
```

## Push Updated Fork

```bash
git push origin main
```

---

# 34. GitHub Pull Requests

A Pull Request (PR) proposes merging changes from one branch into another.

## Create a Pull Request

1. Create a branch.
2. Make changes.
3. Commit changes.
4. Push your branch.
5. Open GitHub.
6. Select Pull Requests.
7. Click New Pull Request.
8. Select base and compare branches.
9. Add a title and description.
10. Submit the pull request.

## Pull Request Concepts

| Concept | Meaning |
|---|---|
| Base | Branch receiving changes |
| Compare | Branch containing proposed changes |
| Reviewer | Person reviewing changes |
| Assignee | Person responsible for the PR |
| Labels | Classification of PR |
| Checks | Automated validation |
| Draft PR | Work-in-progress PR |
| Review | Feedback and approval process |

## Review States

- Approve.
- Comment.
- Request changes.

## Merge Options

- Create a merge commit.
- Squash and merge.
- Rebase and merge.

The available options depend on repository settings.

## Example PR Workflow

```bash
git switch -c feature-registration

# Write code

git add .
git commit -m "Add registration"

git push -u origin feature-registration
```

Open a PR on GitHub.

---

# 35. GitHub Issues

Issues track work and problems.

Common issue types:

- Bug.
- Feature request.
- Task.
- Documentation.
- Improvement.

## Example Issue

Title:

```text
Login button is not working
```

Description:

```text
Problem:
Login button does not respond.

Expected:
User should be redirected after successful authentication.

Actual:
Nothing happens after clicking the button.
```

## Issue Features

- Labels.
- Milestones.
- Assignees.
- Comments.
- Task lists.
- Linked pull requests.
- Issue templates.

## Close an Issue From a Commit or PR

Use supported keywords:

```text
Closes #12
Fixes #12
Resolves #12
```

These keywords can automatically close the linked issue when the relevant change is merged into the repository's default branch.

---

# 36. GitHub Projects

GitHub Projects provides project planning and task tracking.

Views include:

- Table.
- Board.
- Roadmap.

Common fields:

- Status.
- Priority.
- Assignee.
- Start date.
- Target date.
- Iteration.

Example workflow:

```text
Todo
  |
In Progress
  |
In Review
  |
Done
```

Projects can connect issues and pull requests.

---

# 37. GitHub Actions

GitHub Actions is a CI/CD and workflow automation platform.

It runs automated workflows based on repository events or schedules.

## Important Concepts

| Term | Meaning |
|---|---|
| Workflow | Automated process |
| Event | Trigger for a workflow |
| Job | Group of steps executed together |
| Step | Individual task |
| Action | Reusable automation component |
| Runner | Machine executing workflow |
| Artifact | Stored output of a workflow |
| Secret | Protected configuration value |

## Workflow Location

```text
.github/workflows/
```

## Example Workflow

Create:

```text
.github/workflows/ci.yml
```

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build
```

This example assumes the project contains the corresponding npm scripts and lockfile.

## Common GitHub Actions Events

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
  schedule:
```

## Run Workflow Manually

```yaml
on:
  workflow_dispatch:
```

## Scheduled Workflow

```yaml
on:
  schedule:
    - cron: "0 0 * * *"
```

GitHub Actions cron schedules use UTC.

## GitHub Actions Secrets

Navigate to:

Repository → Settings → Secrets and variables → Actions.

Reference a secret:

```yaml
env:
  API_KEY: ${{ secrets.API_KEY }}
```

Do not print secrets in logs.

---

# 38. GitHub Actions CI/CD

CI means Continuous Integration.

CD commonly means Continuous Delivery or Continuous Deployment.

## CI Process

```text
Developer
    |
    v
Push Code
    |
    v
GitHub
    |
    v
GitHub Actions
    |
    v
Install Dependencies
    |
    v
Build
    |
    v
Run Tests
    |
    v
Report Result
```

## CD Process

```text
Successful Build
       |
       v
Deployment Approval
       |
       v
Deploy Application
       |
       v
Production
```

A deployment pipeline can include:

- Build.
- Automated testing.
- Security scanning.
- Artifact creation.
- Deployment.
- Smoke tests.

---

# 39. GitHub Releases

Releases are used to publish versions of software.

Example:

```text
v1.0.0
v1.1.0
v1.2.0
v2.0.0
```

A release can include:

- Release title.
- Release notes.
- Tag.
- Binary files.
- Source code archives.

## Semantic Versioning

Format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.1
```

- MAJOR: Breaking changes.
- MINOR: Backward-compatible features.
- PATCH: Backward-compatible bug fixes.

---

# 40. GitHub Packages

GitHub Packages is a package hosting service.

It supports registries such as:

- npm.
- Maven.
- NuGet.
- RubyGems.
- Container registry.

Uses:

- Hosting internal packages.
- Publishing libraries.
- Sharing container images.
- Integrating package management with CI/CD.

---

# 41. GitHub Security Features

Important GitHub security tools include:

## Dependabot

Detects dependency vulnerabilities and can create update pull requests.

## Code Scanning

Analyzes source code for potential vulnerabilities.

## Secret Scanning

Detects exposed credentials and secrets in supported contexts.

## Branch Protection / Rulesets

Can enforce:

- Required pull request reviews.
- Required status checks.
- Restricted force pushes.
- Restrictions on branch deletion.

## Security Advisories

Help maintainers communicate and coordinate vulnerability disclosures.

---

# 42. GitHub Pages

GitHub Pages hosts static websites directly from GitHub repositories.

Typical use cases:

- Documentation.
- Portfolio websites.
- Project landing pages.
- Static websites.

Example repository:

```text
username.github.io
```

A project site can also use a repository-specific URL.

GitHub Pages is designed for static site hosting, not server-side application hosting.

---

# 43. GitHub Codespaces

GitHub Codespaces provides cloud-hosted development environments.

Features:

- Browser-based VS Code experience.
- Preconfigured development environments.
- Cloud development containers.
- Integrated terminal.
- GitHub repository access.

It helps developers start coding without manually configuring their local machines.

---

# 44. What Is GitLab?

GitLab is a DevSecOps platform that provides Git repository management and software delivery capabilities.

Website:

https://gitlab.com

GitLab supports the entire software development lifecycle.

It provides:

- Git repositories.
- Merge requests.
- Issue tracking.
- CI/CD.
- GitLab Runners.
- Container registry.
- Security scanning.
- Environments.
- Deployment management.
- Project management.

GitLab is available as a hosted service and as self-managed software.

---

# 45. GitLab Features

## Repository Management

Host Git repositories and manage branches.

## Merge Requests

Review and integrate changes.

## Issues

Track bugs, tasks, and features.

## CI/CD

Automate build, testing, and deployment.

## GitLab Runners

Execute CI/CD jobs.

## Container Registry

Store and manage container images.

## Environments

Track deployment targets.

## Security Scanning

Integrate security checks into development pipelines.

## Wiki

Maintain project documentation.

---

# 46. GitLab Architecture

A typical GitLab environment can include:

```text
Developer
    |
    v
GitLab Web Interface
    |
    v
GitLab Application
    |
    +------ Repository Management
    |
    +------ Issue Tracking
    |
    +------ Merge Requests
    |
    +------ CI/CD Pipeline
                 |
                 v
           GitLab Runner
                 |
                 v
          Build and Testing
                 |
                 v
             Deployment
```

GitLab's actual architecture depends on whether it is hosted or self-managed and how it is deployed.

---

# 47. GitLab Projects and Groups

## Project

A GitLab project contains:

- Repository.
- Issues.
- Merge requests.
- Pipelines.
- CI/CD configuration.
- Documentation.

## Group

A group organizes multiple projects and manages shared access.

Example:

```text
Company
  |
  +-- Backend
  |     |
  |     +-- User Service
  |     +-- Payment Service
  |
  +-- Frontend
        |
        +-- Customer Portal
        +-- Admin Portal
```

Groups can contain subgroups and projects.

---

# 48. GitLab Merge Requests

A Merge Request (MR) proposes integrating changes into another branch.

GitLab's MR functionality is comparable to GitHub Pull Requests.

## Create a Merge Request

1. Create a branch.
2. Modify code.
3. Commit changes.
4. Push branch to GitLab.
5. Open Merge Requests.
6. Create a new MR.
7. Select source and target branches.
8. Add title and description.
9. Request review.
10. Merge after required checks and approvals.

Example:

```bash
git switch -c feature-login

git add .

git commit -m "Add login functionality"

git push -u origin feature-login
```

## Merge Request Features

- Code review.
- Discussions.
- Approvals.
- Pipeline status.
- Merge conflict information.
- Related issues.
- Squash commits.
- Merge strategies.

---

# 49. GitLab Issues

GitLab Issues manage project work.

Common uses:

- Bug tracking.
- Feature requests.
- Task management.
- Epics.
- Milestones.
- Labels.
- Assignees.

Example:

```text
Issue #25

Title:
Implement password reset

Description:
Allow users to reset their passwords through email verification.
```

Issues can be linked with merge requests and other project work items.

---

# 50. GitLab CI/CD

GitLab CI/CD is GitLab's integrated automation system.

It is configured primarily through:

```text
.gitlab-ci.yml
```

## Basic GitLab Pipeline

```yaml
stages:
  - build
  - test
  - deploy

build_job:
  stage: build
  script:
    - echo "Building application"

test_job:
  stage: test
  script:
    - echo "Running tests"

deploy_job:
  stage: deploy
  script:
    - echo "Deploying application"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

This is a simple demonstration pipeline. Actual deployment commands and environment configuration must be supplied for a real application.

## Pipeline Stages

```text
Build
  |
  v
Test
  |
  v
Deploy
```

A pipeline can have multiple jobs in each stage.

## Common GitLab CI/CD Keywords

| Keyword | Purpose |
|---|---|
| stages | Defines pipeline stages |
| stage | Assigns a job to a stage |
| script | Commands executed by a job |
| image | Container image for job execution |
| services | Additional service containers |
| variables | Job or pipeline variables |
| before_script | Commands executed before script |
| after_script | Commands executed afterward |
| artifacts | Files retained from a job |
| cache | Reuses files between jobs |
| rules | Controls when jobs run |
| needs | Defines job dependencies |
| environment | Defines a deployment environment |
| include | Includes other CI configuration |
| extends | Reuses job configuration |

---

# 51. GitLab Runners

A GitLab Runner is an application that executes GitLab CI/CD jobs.

Types of runners include:

- Instance runners.
- Group runners.
- Project runners.

Executors include:

- Shell.
- Docker.
- Kubernetes.
- Other supported execution environments.

## Runner Workflow

```text
GitLab Pipeline
      |
      v
Job Created
      |
      v
Runner Picks Job
      |
      v
Execute Script
      |
      v
Return Job Result
      |
      v
GitLab
```

## Registering a Runner

Runner setup depends on the GitLab version and environment.

The general process:

1. Install GitLab Runner.
2. Obtain the appropriate runner authentication token.
3. Register the runner.
4. Configure an executor.
5. Start the runner service.
6. Verify it is available to the project or group.

Consult official documentation for current installation and registration instructions.

---

# 52. GitLab Pipelines

GitLab supports different pipeline types.

## Branch Pipeline

Runs for branch changes.

## Merge Request Pipeline

Runs in connection with a merge request.

## Scheduled Pipeline

Runs on a configured schedule.

## Parent-Child Pipeline

A parent pipeline triggers child pipelines.

## Multi-Project Pipeline

A pipeline in one project triggers a pipeline in another project.

## Pipeline Example

```text
Commit
  |
  v
Pipeline
  |
  +--- Build
  |
  +--- Unit Tests
  |
  +--- Security Scan
  |
  +--- Deploy to Staging
  |
  +--- Integration Tests
  |
  +--- Deploy to Production
```

---

# 53. GitLab Variables and Secrets

GitLab CI/CD variables store configuration values.

Example:

```yaml
deploy_job:
  script:
    - echo "Deploying application"
```

Configure variables through:

Project → Settings → CI/CD → Variables.

Important variable settings may include:

- Protected.
- Masked.
- Hidden, where supported.
- Environment scope.

Reference variables:

```yaml
deploy_job:
  script:
    - ./deploy.sh
  variables:
    DEPLOY_ENV: "staging"
```

For sensitive values, configure protected and appropriately masked variables through GitLab settings.

Avoid printing secrets in job logs.

---

# 54. GitLab Environments

Environments represent deployment destinations.

Examples:

- Development.
- Testing.
- Staging.
- Production.

Example:

```yaml
deploy_staging:
  stage: deploy
  script:
    - echo "Deploying to staging"
  environment:
    name: staging
```

Environments help track deployments and provide deployment history.

GitLab also supports deployment controls and review apps in suitable configurations.

---

# 55. GitLab Container Registry

GitLab Container Registry stores container images.

Example:

```bash
docker build -t my-app:latest .
```

Log in:

```bash
docker login registry.gitlab.com
```

Tag image:

```bash
docker tag my-app:latest registry.gitlab.com/group/project/my-app:latest
```

Push image:

```bash
docker push registry.gitlab.com/group/project/my-app:latest
```

Pull image:

```bash
docker pull registry.gitlab.com/group/project/my-app:latest
```

Use appropriate authentication and access tokens.

---

# 56. GitLab Security and DevSecOps

GitLab provides security capabilities that can be integrated into CI/CD.

Examples include:

- SAST.
- Dependency scanning.
- Secret detection.
- Container scanning.
- DAST.
- Infrastructure as Code scanning.
- License compliance capabilities, depending on edition and configuration.

## What Is DevSecOps?

DevSecOps integrates security practices into the software development and operations lifecycle.

```text
Plan
  |
  v
Code
  |
  v
Build
  |
  v
Test
  |
  v
Security Scan
  |
  v
Deploy
  |
  v
Monitor
```

Security becomes a continuous responsibility rather than a final-stage activity.

---

# 57. GitHub vs GitLab

| Feature | GitHub | GitLab |
|---|---|---|
| Git repository hosting | Yes | Yes |
| Pull requests / Merge requests | Pull Requests | Merge Requests |
| Issue tracking | Yes | Yes |
| Code review | Yes | Yes |
| CI/CD | GitHub Actions | GitLab CI/CD |
| Automation runners | GitHub-hosted and self-hosted runners | GitLab Runners |
| Container registry | GitHub Container Registry | GitLab Container Registry |
| Package registry | GitHub Packages | GitLab Package Registry |
| Security scanning | Yes | Yes |
| Project management | GitHub Projects | GitLab planning and work management |
| Self-managed option | GitHub Enterprise Server | GitLab Self-Managed |
| Static website hosting | GitHub Pages | GitLab Pages |
| DevSecOps integration | Yes | Yes |

## Which One Should You Choose?

### Choose GitHub When:

- You participate in open-source projects.
- Your organization uses GitHub extensively.
- You want GitHub Actions.
- You prefer GitHub's ecosystem and integrations.
- You use GitHub Codespaces.

### Choose GitLab When:

- You want an integrated DevSecOps platform.
- You need GitLab CI/CD.
- Your organization uses self-managed GitLab.
- You want integrated project and deployment workflows.
- Your team prefers GitLab's pipeline model.

Both platforms are excellent choices.

---

# 58. Git Commands Cheat Sheet

## Configuration

```bash
git config --global user.name "Name"
git config --global user.email "email@example.com"
git config --list
```

## Repository

```bash
git init
git clone <url>
git status
```

## Staging and Commit

```bash
git add .
git add <file>
git commit -m "message"
git commit --amend
```

## Branches

```bash
git branch
git branch <name>
git switch <branch>
git switch -c <branch>
git branch -d <branch>
git branch -a
```

## Merge and Rebase

```bash
git merge <branch>
git merge --abort
git rebase <branch>
git rebase --continue
git rebase --abort
```

## Remote

```bash
git remote -v
git remote add origin <url>
git fetch origin
git pull origin main
git push origin main
```

## Stash

```bash
git stash
git stash list
git stash apply
git stash pop
git stash drop
```

## History

```bash
git log
git log --oneline
git log --graph --all
git show <commit>
git blame <file>
```

## Undo

```bash
git restore <file>
git restore --staged <file>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert <commit>
```

## Tags

```bash
git tag
git tag v1.0.0
git push origin --tags
```

---

# 59. Common Git Errors and Solutions

## Error 1: Nothing to Commit

Message:

```text
nothing to commit, working tree clean
```

Meaning:

There are no staged or unstaged changes to commit.

Solution:

```bash
git status
```

Check whether the intended changes were saved.

## Error 2: Remote Origin Already Exists

Message:

```text
error: remote origin already exists
```

Solution:

```bash
git remote -v

git remote set-url origin <new-url>
```

Alternatively, remove and add it again:

```bash
git remote remove origin

git remote add origin <new-url>
```

## Error 3: Authentication Failed

Possible causes:

- Invalid credentials.
- Expired token.
- Incorrect SSH key.
- Missing repository permissions.

Solutions:

- Check account access.
- Refresh the HTTPS credential.
- Configure SSH correctly.
- Verify repository permissions.

## Error 4: Rejected Push

Message:

```text
! [rejected] main -> main (non-fast-forward)
```

Solution:

```bash
git fetch origin

git pull --rebase origin main

git push origin main
```

Resolve any conflicts if required.

## Error 5: Merge Conflict

Solution:

```bash
git status
```

Edit conflicting files, then:

```bash
git add .
git commit
```

For an active rebase, use:

```bash
git rebase --continue
```

## Error 6: Detached HEAD

Check:

```bash
git status
```

Return to a branch:

```bash
git switch main
```

If you want to preserve work created in detached HEAD:

```bash
git switch -c save-my-work
```

## Error 7: Accidentally Committed a File

If the commit is local and has not been shared:

```bash
git rm --cached filename
git commit --amend
```

Add the file to `.gitignore` if appropriate.

If a secret was exposed, revoke or rotate the credential. Removing it from the latest commit does not guarantee removal from repository history or copies.

---

# 60. Git Best Practices

1. Use meaningful commit messages.
2. Commit small logical changes.
3. Create feature branches.
4. Avoid committing secrets.
5. Maintain a proper `.gitignore`.
6. Pull or fetch regularly.
7. Review code before merging.
8. Write useful pull request descriptions.
9. Protect important branches.
10. Run tests before pushing.
11. Avoid unnecessary force pushes.
12. Use semantic versioning.
13. Delete merged feature branches when appropriate.
14. Keep commits focused.
15. Document important changes.
16. Use CI/CD automation.
17. Follow a consistent branching strategy.
18. Never rewrite shared history without coordination.
19. Use SSH keys or secure credential management.
20. Regularly review repository permissions.

---

# 61. Real-World Developer Workflow

Consider a team developing an e-commerce application.

Team members:

- Developer A: Backend.
- Developer B: Frontend.
- Developer C: Testing.
- Developer D: DevOps.

## Step 1: Clone Repository

```bash
git clone https://github.com/company/ecommerce.git

cd ecommerce
```

## Step 2: Create Feature Branch

```bash
git switch -c feature/user-login
```

## Step 3: Develop Feature

Modify files:

```text
src/
  |
  +-- controllers/
  |
  +-- services/
  |
  +-- routes/
```

## Step 4: Check Changes

```bash
git status
git diff
```

## Step 5: Stage Changes

```bash
git add .
```

## Step 6: Commit

```bash
git commit -m "Implement user login"
```

## Step 7: Push

```bash
git push -u origin feature/user-login
```

## Step 8: Create Pull Request

Create a PR from:

```text
feature/user-login → main
```

## Step 9: Code Review

The reviewer checks:

- Code quality.
- Security.
- Performance.
- Test coverage.
- Application behavior.

## Step 10: CI/CD

GitHub Actions or GitLab CI/CD runs:

- Build.
- Unit tests.
- Integration tests.
- Security checks.

## Step 11: Merge

After approval and successful required checks, merge the PR or MR.

## Step 12: Deployment

The deployment pipeline deploys the application to the appropriate environment.

## Complete Workflow

```text
Clone
  |
  v
Create Branch
  |
  v
Write Code
  |
  v
Git Add
  |
  v
Git Commit
  |
  v
Git Push
  |
  v
Pull Request / Merge Request
  |
  v
Code Review
  |
  v
CI/CD Pipeline
  |
  v
Merge
  |
  v
Deployment
  |
  v
Production
```

---

# 62. Git, GitHub and GitLab Interview Questions and Answers

## Beginner-Level Questions

### Q1. What is Git?

Git is a distributed version control system used to track changes in source code.

### Q2. What is GitHub?

GitHub is a platform that hosts Git repositories and provides collaboration features.

### Q3. What is GitLab?

GitLab is a DevSecOps platform that provides Git repository hosting, collaboration, CI/CD, and security capabilities.

### Q4. What is the difference between Git and GitHub?

Git is the version control system. GitHub is a platform that hosts Git repositories.

### Q5. What is a repository?

A repository is a project managed by Git, including its files and version history.

### Q6. What is a commit?

A commit is a saved snapshot of the repository's tracked changes.

### Q7. What is a branch?

A branch is a movable reference to a line of development.

### Q8. What is HEAD?

HEAD represents the current checkout, usually the current branch or commit.

### Q9. What is staging?

Staging prepares selected changes for the next commit.

### Q10. What is cloning?

Cloning creates a local copy of a remote repository.

## Intermediate-Level Questions

### Q11. Difference between fetch and pull?

Fetch downloads remote changes without integrating them. Pull fetches and integrates them.

### Q12. Difference between merge and rebase?

Merge combines histories, usually preserving their branch structure. Rebase reapplies commits onto a new base and rewrites their commit identities.

### Q13. What is a merge conflict?

A conflict occurs when Git cannot automatically reconcile competing changes.

### Q14. What is Git stash?

Stash temporarily stores uncommitted changes.

### Q15. What is cherry-pick?

Cherry-pick applies a specific commit's changes to the current branch.

### Q16. What is Git revert?

Revert creates a new commit that reverses the changes introduced by an earlier commit.

### Q17. What is Git reset?

Reset moves the current branch reference and may also update the staging area and working directory.

### Q18. What is Git rebase?

Rebase reapplies commits onto another base commit.

### Q19. What is .gitignore?

It specifies intentionally untracked files that Git should ignore.

### Q20. What is a remote repository?

A remote repository is another repository accessible through a remote reference, often hosted on GitHub or GitLab.

## Advanced-Level Questions

### Q21. What is Git Flow?

Git Flow is a branching model that uses main, develop, feature, release, and hotfix branches.

### Q22. What is a detached HEAD?

A detached HEAD occurs when the current checkout points directly to a commit instead of a branch.

### Q23. What is Git reflog?

Reflog records local reference updates and can help recover previous repository states.

### Q24. What is Git bisect?

Bisect uses binary search to locate the commit that introduced a problem.

### Q25. What is Git submodule?

A submodule allows one Git repository to include another repository at a specific commit.

### Q26. What is Git worktree?

Worktree allows multiple working directories to use one local Git repository.

### Q27. What is a Git hook?

A Git hook is a script executed at specific points in Git operations.

### Q28. What is force push?

Force push updates remote references even when the update is not a normal fast-forward update.

### Q29. Why is force-with-lease safer?

It checks that the remote reference has not changed unexpectedly before updating it.

### Q30. What is semantic versioning?

Semantic versioning uses MAJOR.MINOR.PATCH to communicate software version changes.

## GitHub Questions

### Q31. What is a Pull Request?

A pull request proposes changes from one branch to another and facilitates review.

### Q32. What is a Fork?

A fork is a server-side copy of a repository.

### Q33. What is GitHub Actions?

GitHub Actions automates workflows, including CI/CD.

### Q34. What is a GitHub Runner?

A runner is a machine that executes GitHub Actions jobs.

### Q35. What are GitHub Secrets?

Secrets are protected values used in workflows, such as deployment credentials.

### Q36. What is Dependabot?

Dependabot helps identify vulnerable or outdated dependencies and can propose updates.

### Q37. What is GitHub Pages?

GitHub Pages hosts static websites from GitHub repositories.

## GitLab Questions

### Q38. What is GitLab CI/CD?

GitLab CI/CD automates software building, testing, and deployment.

### Q39. What is a GitLab Runner?

A GitLab Runner executes CI/CD jobs.

### Q40. What is .gitlab-ci.yml?

It is the primary configuration file for GitLab CI/CD pipelines.

### Q41. What is a GitLab Merge Request?

It proposes merging changes from one branch into another.

### Q42. What are GitLab stages?

Stages organize jobs into pipeline phases such as build, test, and deploy.

### Q43. What is a GitLab environment?

An environment represents a deployment destination, such as staging or production.

### Q44. What is a GitLab Container Registry?

It stores and distributes container images.

### Q45. What is DevSecOps?

DevSecOps integrates security throughout software development and operations.

---

# 63. Glossary

| Term | Definition |
|---|---|
| Git | Distributed version control system |
| GitHub | Git repository hosting and collaboration platform |
| GitLab | DevSecOps and Git repository platform |
| Repository | Project with version history |
| Commit | Recorded project snapshot |
| Branch | Development reference |
| Merge | Combining changes |
| Rebase | Reapplying commits onto another base |
| Clone | Copying a repository |
| Fork | Creating a server-side repository copy |
| Pull | Fetching and integrating changes |
| Push | Uploading commits |
| Fetch | Downloading remote changes |
| Stash | Temporarily storing uncommitted changes |
| Tag | Named commit reference |
| HEAD | Current checkout reference |
| Origin | Conventional remote name |
| Upstream | Source branch or repository |
| PR | Pull Request |
| MR | Merge Request |
| CI | Continuous Integration |
| CD | Continuous Delivery or Deployment |
| Pipeline | Automated sequence of jobs |
| Runner | Machine executing CI/CD jobs |
| Artifact | Stored output from a build or job |
| DevSecOps | Development, security, and operations integration |
| SAST | Static Application Security Testing |
| DAST | Dynamic Application Security Testing |
| Container Registry | Storage for container images |
| Git Hook | Script triggered by a Git event |

---

# 64. Official Documentation and Learning Resources

Use official documentation for the latest commands, platform features, configuration options, and security guidance.

## Git

- Official Website: https://git-scm.com/
- Git Documentation: https://git-scm.com/doc
- Git Book: https://git-scm.com/book/en/v2
- Git Reference: https://git-scm.com/docs

## GitHub

- GitHub: https://github.com/
- GitHub Docs: https://docs.github.com/
- GitHub Actions: https://docs.github.com/en/actions
- GitHub Skills: https://skills.github.com/
- GitHub Security: https://docs.github.com/en/code-security

## GitLab

- GitLab: https://gitlab.com/
- GitLab Documentation: https://docs.gitlab.com/
- GitLab CI/CD: https://docs.gitlab.com/ci/
- GitLab Runner: https://docs.gitlab.com/runner/
- GitLab Security: https://docs.gitlab.com/user/application_security/

---

# 65. Recommended Learning Roadmap

Follow this order to learn Git, GitHub, and GitLab effectively.

## Level 1: Git Fundamentals

Learn:

- Version control concepts.
- Git installation.
- git init.
- git clone.
- git add.
- git commit.
- git status.
- git log.

## Level 2: Git Branching

Learn:

- git branch.
- git switch.
- git merge.
- git rebase.
- Conflict resolution.
- Git stash.

## Level 3: Git Advanced Concepts

Learn:

- Git reset.
- Git revert.
- Git cherry-pick.
- Git reflog.
- Git bisect.
- Git hooks.
- Git submodules.

## Level 4: GitHub

Learn:

- Repository creation.
- Remote configuration.
- Forking.
- Pull requests.
- Issues.
- Projects.
- Code reviews.
- Releases.

## Level 5: GitHub Actions

Learn:

- YAML.
- Workflows.
- Jobs.
- Steps.
- Runners.
- Artifacts.
- Secrets.
- CI/CD pipelines.

## Level 6: GitLab

Learn:

- GitLab projects and groups.
- Merge requests.
- Issues.
- GitLab CI/CD.
- Runners.
- Pipelines.
- Variables.
- Environments.
- Container Registry.

## Level 7: Real-World Projects

Practice:

1. Build a project locally.
2. Track it using Git.
3. Push it to GitHub.
4. Create feature branches.
5. Work with pull requests.
6. Configure GitHub Actions.
7. Create a GitLab project.
8. Configure GitLab CI/CD.
9. Deploy an application.
10. Practice code review and conflict resolution.

---

# Final Summary

Git, GitHub, and GitLab are closely related but serve different purposes.

**Git**
- Tracks code changes.
- Maintains project history.
- Supports branching and merging.
- Works locally and offline.

**GitHub**
- Hosts Git repositories.
- Supports pull requests and collaboration.
- Provides GitHub Actions for automation.
- Offers project management and development tools.

**GitLab**
- Hosts Git repositories.
- Supports merge requests and collaboration.
- Provides integrated CI/CD.
- Offers DevSecOps and self-managed deployment options.

The most important practical workflow to remember is:

```bash
git clone <repository-url>

git switch -c feature-branch

# Make code changes

git add .

git commit -m "Meaningful commit message"

git push -u origin feature-branch
```

Then create a Pull Request on GitHub or a Merge Request on GitLab, review the changes, run automated checks, and merge when approved.

**Learning Git deeply is an essential skill for software developers, DevOps engineers, cloud engineers, QA engineers, and platform engineers.**
