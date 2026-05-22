# Study Notes: Git & GitHub Basics

## 1) What is Git?
Git tracks changes to files over time so you can view history and revert when needed.

### Common commands
- `git status` — see what changed
- `git add <file>` — stage changes
- `git commit -m "message"` — save staged changes to history
- `git push` — send commits to GitHub

## 2) What is GitHub?
GitHub is a website that hosts Git repositories and supports collaboration via branches and pull requests.

## 3) Meaningful commits
A good commit:
- includes a clear change
- uses a useful message
- avoids vague messages like "update" or "stuff"

## 4) Branches and why they matter
A branch lets you work on a feature without affecting `main`.
- Create a branch: `git checkout -b feature/add-resources`
- Commit changes on the branch
- Open a pull request to merge into `main`

## 5) Pull requests (PRs)
A PR is a request to merge your branch into `main`. It helps others review changes before merging.

### Checklist for beginners
- [ ] Commit small, focused changes
- [ ] Keep commit messages descriptive
- [ ] Use a feature branch for new work
- [ ] Open a PR with a clear title and description

