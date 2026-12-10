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
