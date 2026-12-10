# Git Workflow Practice

A practical project demonstrating Git fundamentals and GitHub collaboration workflows, including repository setup, commits, branching, merging, conflict resolution, remote synchronization, pull requests and version tagging.

## 1. Project Overview

This project demonstrates how to manage a software project using Git and GitHub.

The practical exercises cover:
- Repository initialization and configuration.
- Creating meaningful commits.
- Feature development using branches.
- Merging branches and resolving conflicts.
- Connecting a local repository to GitHub.
- Pushing and pulling changes.
- Creating and merging pull requests.
- Forking and contributing to an external repository.
- Managing ignored files and release tags.

## 2. Repository Links

- **Main repository:** https://github.com/Iriase-Abumen/Git_workflow
- **Forked repository:** https://github.com/Iriase-Abumen/Spoon-Knife
- **External contribution:** https://github.com/octocat/Spoon-Knife/pull/42681
- **Pull Request #1:** https://github.com/Iriase-Abumen/Git_workflow/pull/1
- **Pull Request #2:** https://github.com/Iriase-Abumen/Git_workflow/pull/2
- **Branches:** https://github.com/Iriase-Abumen/Git_workflow/branches
- **Commit history:** https://github.com/Iriase-Abumen/Git_workflow/commits/main

## 3. Repository Setup and Initial Commit

The project was initialized using Git.

```bash
git config --global user.name "Iriase-abumen"
git config --global user.email "Iriaseabumen1@gmail.com"
git init
```

The first commit created the project README:

```bash
git add README.md
git commit -m "Add README with project title"
```

The application was subsequently added in a separate commit:

```bash
git add app.py
git commit -m "Add app.py with Hello message"
```

This demonstrates the use of atomic commits, where each commit represents a logical change.

## 4. Key Git Concepts

| Concept | Description |
|---|---|
| Repository | A project directory whose history is tracked by Git. |
| Staging area | The area where changes are prepared before committing. |
| Commit | A saved snapshot of staged changes. |
| Branch | An independent line of development. |
| Merge | Combines changes from different branches. |
| Remote | A repository hosted elsewhere, such as GitHub. |
| Fork | A personal copy of another user's repository. |
| Pull request | A request to review and merge changes into another branch. |
| .gitignore | Specifies files and directories Git should ignore. |
| Tag | A reference to a specific commit, often used for releases. |

## 5. Branching and Feature Development

The project uses separate branches to demonstrate feature development and documentation.

| Branch | Purpose |
|---|---|
| `main` | Stable and integrated project code. |
| `feature/greeting` | Modified `app.py` to request the user's name. |
| `docs/explain-readme` | Added project documentation. |
| `docs/workflow-evidence` | Expanded workflow documentation and assessment evidence. |

A feature branch was created using:

```bash
git switch -c feature/greeting
```

Changes were made to `app.py` and committed separately before merging into `main`.

### Merge Conflict Resolution

A merge conflict was deliberately introduced by modifying the same line of `app.py` on two branches.

Git identified the conflicting changes during the merge.

The conflict was resolved manually by editing the affected file, removing the conflict markers and committing the resolved version.

This demonstrated how Git handles conflicting changes during collaborative development.

## 6. Remote Synchronization with GitHub

The local repository was connected to GitHub using:

```bash
git remote add origin https://github.com/Iriase-Abumen/Git_workflow.git
```

The main branch was pushed:

```bash
git push -u origin main
```

The feature branch was also published:

```bash
git push -u origin feature/greeting
```

Documentation branches were pushed to GitHub as well.

Other synchronization commands used include:

```bash
git fetch origin
git pull origin main
git push origin main
git remote -v
```

These commands demonstrate how local and remote repositories are synchronized.

## 7. Pull Requests and Collaboration Workflow

Pull requests were used to demonstrate reviewing and integrating changes through GitHub.

### Pull Request #1

**Branch:** `docs/explain-readme`  
**Target:** `main`

This pull request introduced project documentation, key Git concepts, branching information and remote synchronization instructions.

[View Pull Request #1](https://github.com/Iriase-Abumen/Git_workflow/pull/1)

### Pull Request #2

**Branch:** `docs/workflow-evidence`  
**Target:** `main`

This pull request introduced expanded workflow documentation and evidence of the practical Git exercises.

[View Pull Request #2](https://github.com/Iriase-Abumen/Git_workflow/pull/2)

Both pull requests were merged into `main`.

### External Repository Contribution

A fork of the `octocat/Spoon-Knife` repository was also used to practise contributing to an existing project.

The exercise involved:
1. Forking the original repository.
2. Cloning the fork locally.
3. Creating a feature branch.
4. Making and committing a change.
5. Pushing the branch to GitHub.
6. Opening a pull request against the original repository.

[View External Pull Request #42681](https://github.com/octocat/Spoon-Knife/pull/42681)

## 8. Git Ignore and Repository Hygiene

A `.gitignore` file was created to prevent unnecessary files and sensitive configuration files from being tracked.

```gitignore
# Build artifacts
build/
*.pyc
__pycache__/

# Secrets
.env
```

This keeps generated files and environment-specific configuration out of version control.

## 9. Version Tagging

A release tag was created to identify a particular version of the project.

```bash
git tag v1.0.0
git push origin v1.0.0
```

The tag `v1.0.0` demonstrates basic Git version tagging.

## 10. Practical Evidence

The repository includes a `Screenshot/` directory containing screenshots of the practical exercises and GitHub workflow.

Additional evidence can be verified through:

- [Repository branches](https://github.com/Iriase-Abumen/Git_workflow/branches)
- [Commit history](https://github.com/Iriase-Abumen/Git_workflow/commits/main)
- [Pull requests](https://github.com/Iriase-Abumen/Git_workflow/pulls)
- [Release tags](https://github.com/Iriase-Abumen/Git_workflow/tags)
- [Screenshot directory](https://github.com/Iriase-Abumen/Git_workflow/tree/main/Screenshot)

To inspect the commit history locally:

```bash
git log --oneline --graph --decorate --all
```

To inspect local and remote branches:

```bash
git branch -avv
```

To verify the remote configuration:

```bash
git remote -v
```

## 11. Conclusion

This project provided practical experience with Git version control and GitHub collaboration workflows.

It demonstrates repository management, feature branching, commit history management, merge conflict resolution, remote synchronization, pull requests, external repository contributions and version tagging.

The exercises provide a foundation for using Git and GitHub in collaborative software development and DevOps environments.