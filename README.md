# Git Practice
## Links
- Fork: https://github.com/Iriase-Abumen/Spoon-Knife
- Pull request: https://github.com/octocat/Spoon-Knife/pull/42681

## Initial commit
The history starts with commit `d06b038` ("Add README with project title"). A commit is a saved snapshot of the staged files plus a message, and the initial commit is the root that every later commit builds on. I then added `app.py` in a separate commit so each commit does one thing.

## Key concepts
- **Repository**: a project folder whose history Git tracks (`git init`).
- **Staging area (index)**: `git add` picks which changes go into the next commit.
- **Commit**: a snapshot with a message (`git commit -m "..."`).
- **Branch**: an independent line of work, so features don't touch `main` until ready.
- **Merge**: combines two branches. If both changed the same line, Git reports a conflict that I resolve by hand by removing the conflict markers.
- **Remote**: a copy of the repo on GitHub, named `origin`.
- **Fork and Pull Request**: a fork is my own copy of someone else's repo. A pull request asks for my branch's changes to be reviewed and merged.
- **.gitignore**: lists files Git should not track, such as `build/` and `.env`.
- **Tag**: a label on a specific commit, used here for the `v1.0.0` release.

## Branches
| Branch | Purpose |
|---|---|
| `main` | Stable code |
| `feature/greeting` | Made `app.py` ask for a name; merged into `main` with a conflict resolved |
| `docs/explain-readme` | Added this documentation; merged through a pull request |

## Remote sync
Commands used to connect and sync with GitHub:
- `git remote add origin <url>` connects the local repo to GitHub
- `git push -u origin main` publishes `main` and sets up tracking
- `git push origin feature/greeting` publishes a branch
- `git push origin v1.0.0` publishes the release tag
- `git pull` brings merged changes from GitHub back to my machine

## Collaboration
Pull requests are listed in the Links section above and in this repo's Pull requests tab.

## Step-by-step workflow I followed
1. **Setup:** `git config --global user.name` and `user.email`, then `git init`.
2. **Initial commit:** `git add README.md` then `git commit -m "Add README with project title"`.
3. **Second commit:** `git add app.py` then `git commit -m "Add app.py with Hello message"`, kept separate so each commit is atomic.
4. **Feature branch:** `git switch -c feature/greeting`, changed `app.py` to ask for a name, committed.
5. **Conflict:** changed the same line of `app.py` on `main`, then ran `git merge feature/greeting`, which stopped with a conflict. I edited `app.py`, removed the `<<<<<<<`, `=======` and `>>>>>>>` markers, then ran `git add app.py` and `git commit`.
6. **Remote sync:** `git remote add origin <url>`, `git push -u origin main`, `git push origin feature/greeting`, `git push origin v1.0.0`.
7. **Fork and PR to another project:** forked octocat/Spoon-Knife, cloned my fork, created `feature/add-my-note`, pushed it, and opened [pull request 42681](https://github.com/octocat/Spoon-Knife/pull/42681).
8. **Hygiene:** created `.gitignore` (build/, *.pyc, __pycache__/, .env) and tagged `v1.0.0`.
9. **Collaboration in this repo:** created `docs/explain-readme`, pushed it, opened [pull request 1](https://github.com/Iriase-Abumen/Git_workflow/pull/1), merged it, then ran `git pull` to sync.

## Evidence: commit graph
```text
* 188635e (HEAD -> docs/workflow-evidence, origin/main, origin/HEAD, main) added screenshots
*   3898a24 Merge pull request #1 from Iriase-Abumen/docs/explain-readme
|\  
| * d2e5071 (origin/docs/explain-readme, docs/explain-readme) Document initial commit, key concepts, branches and remote sync
|/  
* e63a45f Add links to fork and pull request
* 31ef4e4 (tag: v1.0.0) Add .gitignore for build artifacts and secrets
*   6c44927 Merge branch 'feature/greeting'
|\  
| * 81119b8 (origin/feature/greeting, feature/greeting) Made app.py personal by asking fo rname
* | e057d24 change greeting main
|/  
* c70015f Add app.py with Hello message
* d06b038 Add README with project title
```

## Evidence: branches (local and remote)
```text
  docs/explain-readme
* docs/workflow-evidence
  feature/greeting
  main
  remotes/origin/HEAD -> origin/main
  remotes/origin/docs/explain-readme
  remotes/origin/feature/greeting
  remotes/origin/main
```

## Evidence: tags
```text
v1.0.0
```

## Evidence: remote
```text
origin	https://github.com/Iriase-Abumen/Git_workflow.git (fetch)
origin	https://github.com/Iriase-Abumen/Git_workflow.git (push)
```
