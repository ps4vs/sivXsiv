# Git

## Basic Commands

```bash
# Check status
git status

# Add files
git add <file>
git add .  # all files

# Commit
git commit -m "message"

# Push
git push origin <branch>

# Pull
git pull
```

## Branching

```bash
# Create new branch
git checkout -b <branch-name>

# Switch branch
git checkout <branch-name>

# List branches
git branch

# Delete branch
git branch -d <branch-name>
```

## Undoing Changes

```bash
# Discard changes in working directory
git checkout -- <file>

# Unstage file
git reset HEAD <file>

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1
```

## Common Workflows

Add your own workflows here...