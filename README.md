# Everyday Git commands that actually work

A concise, friendly guide that covers ~95% of everyday Git use‑cases.

Don't forget to ⭐ this repo

---

## Table of Contents

- [Starting with a Project](#starting-with-a-project)
- [Working with Code](#working-with-code)
- [Working with Branches](#working-with-branches)
- [Fixing Your Mistakes](#fixing-your-mistakes)
- [Working with Others](#working-with-others)
- [Some Advanced Stuff](#some-advanced-stuff)
- [Oh No! Emergency Help](#oh-no-emergency-help)
- [Quick Commands](#quick-commands)
- [Common Problems](#common-problems)

---

## Starting with a Project

### Clone a repo and start working

```bash
git clone <project-link>
cd <project-folder>
```

### Switch to a branch

```bash
git switch <branch-name>
```

### Get the latest code

```bash
git pull
```

---

## Working with Code

### See what changed

```bash
git status
```

### Save all changes

```bash
git add .
git commit -m "describe what you changed"
```

### Push your commits to remote

```bash
git push
```

### Save only specific files

```bash
git add file1.js file2.css
git commit -m "your message"
```

### Unstage a file you added by mistake

```bash
git restore --staged <filename>
```

---

## Working with Branches

### Create a new branch and switch to it

```bash
git switch -c <new-branch-name>
```

### Delete a local branch

```bash
git branch -d <branch-name>      # safe delete
git branch -D <branch-name>      # force delete
```

### Delete a remote branch

```bash
git push origin --delete <branch-name>
```

### Rename the current branch

```bash
git branch -m <new-name>
git push origin -u <new-name>
git push origin --delete <old-name>
```

---

## Fixing Your Mistakes

### Discard all local changes (careful!)

```bash
git restore .
```

### Discard changes in a single file

```bash
git restore <filename>
```

### Forgot to add some files to the last commit

```bash
git add <forgotten-files>
git commit --amend --no-edit
```

### Change the last commit message

```bash
git commit --amend -m "new message"
```

### Undo the last commit but keep the changes (back to staging)

```bash
git reset --soft HEAD~1
```

### Undo the last commit and throw away the changes

```bash
git reset --hard HEAD~1
```

### Fix a commit that is already pushed (use only on your own branch)

```bash
git commit --amend
git push --force
```

> Only do this on branches that no one else is using.

---

## Working with Others

### Pull the latest changes

```bash
git pull
```

### You have local changes and `git pull` is complaining

Save your work temporarily:

```bash
git stash
```

Get the new changes:

```bash
git pull
```

Restore your work:

```bash
git stash pop
```

### Resolve merge conflicts

1. Open the files with conflicts.
2. Look for these markers: `<<<<<<<`, `=======`, `>>>>>>>`.
3. Choose which code to keep and delete the rest plus the markers.
4. Save the file.
5. Stage and continue:

```bash
git add <fixed-files>
git merge --continue
```

To start over:

```bash
git merge --abort
```

### Update your feature branch with `main`

```bash
git switch main
git pull
git switch <your-branch>
git merge main
```

Fix conflicts if they appear, then:

```bash
git add .
git merge --continue
git push
```

---

## Some Advanced Stuff

### Squash several commits into one

```bash
git reset --soft HEAD~<number-of-commits>
git commit -m "combined message"
git push --force
```

### Copy a single commit from another branch (cherry-pick)

Find the commit hash (looks like `a1b2c3d`):

```bash
git log
```

Then:

```bash
git cherry-pick <commit-hash>
```

### Update your branch without a merge commit (rebase)

```bash
git pull --rebase
```

If you get conflicts:

1. Fix them.
2. Stage: `git add <files>`.
3. Continue: `git rebase --continue`.
4. Push with force: `git push --force`.

To cancel the rebase:

```bash
git rebase --abort
```

---

## Oh No! Emergency Help

### Revert a bad commit that was already pushed

```bash
git revert <commit-hash>
git push
```

This creates a new commit that undoes the bad one.

### Make your local branch exactly match a remote branch (dangerous)

```bash
git reset --hard origin/<other-branch-name>
```

> This deletes all local changes that are not on `origin/<other-branch-name>`.

### Completely drop the last few commits (dangerous)

```bash
git reset --hard HEAD~<number-of-commits>
git push --force
```

> This permanently removes those commits from history (for everyone using that branch).

### Try to recover something you deleted

You might be able to find it in the reflog:

```bash
git reflog
```

Find the commit you want and then:

```bash
git cherry-pick <commit-hash>
```

---

## Quick Commands

```bash
# See what changed
git status

# Save changes
git add .
git commit -m "message"
git push

# Get latest code
git pull

# Make a new branch
git switch -c <branch-name>

# Change branches
git switch <branch-name>

# Undo all changes
git restore .

# Save work for later
git stash

# Get saved work back
git stash pop
```

---

## Common Problems

**"Your branch has diverged"**

```bash
git pull --rebase
```

**"Merge conflict"**

- Open the file, fix it manually.
- Run `git add <file>` and `git merge --continue`.

**"Permission denied"**

- Check your credentials.
- Make sure you have access to the repository.

---

That's it. When you're confused, `git status` is your best friend.
