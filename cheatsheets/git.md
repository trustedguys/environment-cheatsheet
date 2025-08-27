# Commmon Git commands

> [!NOTE]
> Most of the actions listed in the following code snippets is doable also from the VisualCode GUI. See `Source Control` tab on the left sidebar.

## New project

```powershell

# Clone repository from GitHub
git clone https://github.com/<user-or-organization-name>/<repo-name>
# e.g.
git clone https://github.com/trustedguys/environment-cheatsheet

# Configure your username and email (to be used as your identity when commiting changes)
git config --global user.name '<your name>'
git config --global user.email '<your email>'
```

## Working with existing project

```powershell
# Add all changed files (since the last commit) to the `staged` set (i.e. set of changes
# registered for the next commit)
git add *
# You may need to manually specify also .* files pattern as hidden files (starting with `.`)
# like `.gitignore` are ignored by git by default
git add .*

# List files added to the `staged` set
git status

# Commit changes with a message
git commit -m '<your message>'
# Adds changes to the last commit without modifying its message
git commit --ammend --no-edit

# Show commit history
git log --oneline

# Push commits to the remote server (e.g. GitHub)
git push
# Override remote server's history if it missmatches the local one (use with caution!)
# This may be needed e.g. when you've ammend changes to the commit that you've already
# pushed to the remote. All major branches in your projects (`main`, `developo`) should
# be protected against forced pushes (see repository settings e.g. on GitHub)
git push --force

# Pull changes from the remote server (e.g. when someone else works on the same branch)
git pull
```

## Branches

```powershell

# Check current branch
git branch
# List all branches (local and remote)
git branch -a
# Create and switch to a new branch (will initially have the same commits history as the current branch)
git switch -c <branch-name>
# Switch to an existing branch
git checkout <branch-name>

# Merge changes from another branch into the current one
git merge <another-branch-name>
```
