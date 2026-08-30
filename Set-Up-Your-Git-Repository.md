# Set Up Your Git Repository

> **Section 0 · Chapter 1**

Everything you build in this bootcamp lives in **one Git repository**. Each chapter is a self-contained folder inside it. Before writing any React, let's create that repository so your work is versioned from day one.

## Why one repository?

- You clone once and have every example locally.
- You can `git diff` your work against the boilerplate to see exactly what you changed.
- Each chapter folder is runnable on its own, but they share tooling at the root (formatting, ignore rules).

This layout is called a **monorepo** (many projects, one repo).

## Concept: the three states in Git

| State | Meaning | Command to move here |
|-------|---------|----------------------|
| Working directory | Files you edit | (just edit files) |
| Staging area | Changes marked for the next commit | `git add <file>` |
| Repository | Committed history | `git commit` |

## Run it

Open a terminal in the folder where you keep projects.

```bash
# 1. Create and enter the project folder
mkdir react-bootcamp && cd react-bootcamp

# 2. Initialize a git repository
git init

# 3. Set the default branch name (modern convention)
git branch -M main
```

Now create two files at the root. A `.gitignore` keeps generated files out of history, and a `README.md` describes the repo.

**`.gitignore`** (boilerplate — complete the TODOs):

```gitignore
# Dependencies
node_modules/

# Build output
dist/
build/

# Logs
*.log

# Editor / OS files
.DS_Store
.vscode/*
!.vscode/extensions.json

# TODO: add the env file pattern so secrets never get committed
# (hint: it starts with a dot and ends with "env")
```

**`README.md`** (boilerplate):

```markdown
# React Bootcamp — My Solutions

My worked solutions for the React Bootcamp wiki.

## Chapters
<!-- TODO: you'll add a line per chapter as you complete them -->

## How to run a chapter
See each chapter's own README, or the wiki.
```

Make your first commit:

```bash
git add .gitignore README.md
git commit -m "chore: initialize bootcamp monorepo"
```

## Push to a remote (optional but recommended)

Create an empty repository on GitHub/GitLab (no README), then:

```bash
git remote add origin <your-repo-url>
git push -u origin main
```

> **Never** commit secrets, API keys, or `node_modules/`. That's what `.gitignore` is for.

## Working per chapter: the branch workflow

For each chapter, work on a branch so `main` always has your finished, working solutions.

```bash
git switch -c chapter/jsx      # start a chapter
# ...do the work...
git add .
git commit -m "feat(jsx): complete JSX chapter"
git switch main
git merge chapter/jsx          # bring it back to main
```

## Your turn

1. Finish the `.gitignore` `TODO` (add `.env`).
2. Make the initial commit.
3. Run `git log --oneline` — you should see exactly one commit.

**Done looks like:** `git status` reports a clean working tree and `git log` shows your init commit.

---

Next: [Scaffold Your First React App](Scaffold-Your-First-React-App) →
