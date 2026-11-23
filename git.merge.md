# Git Merge

**Merge preseves history** by taking the history from one branch and integrate into another.

## Basics

- `git merge` preserves history from both branches after merge
- Run `git commit` or `git stash` before starting a merge

## Fast Forward merge

- If target branch has not moved since you created feature branch, `git merge` moves pointer to latest commit.

Before Merge

```sh
    C---D---E feature (source)
    /
A---B   main (target) (HEAD)
```

After Merge

```sh
    C---D---E feature (source) (HEAD)
    /
A---B   main (target)
```

> fast-forward merge (--ff) is Git's default behavior

## True Merge (Three-way merge)

- If the current branch (target) and source branch have both diverged from their common ancestor, `git merge` performs a three-way merge

Before Merge

```sh
      C---D---E feature (source)
     /
A---B---F---G---H main (target)
```

After Merge

```sh
      C---D---E feature (source)
     /         \
A---B---F---G---H---I main (target)
```

There are 2 cases possible:

1. **Auto-Merge Success**: If Git can resolve all differences by itself, it automatically merges the branches and creates a merge commit.

2. **Merge Conflict**: If Git is unable to resolve conflicts automatically, it pauses the merge, modifies the files with conflict markers, and asks you to resolve them:
   - Remove the conflict markers in all affected files.
   - Run `git add <file>` to stage each resolved file.
   - Once **all** files are staged, run `git merge --continue` to conclude the merge and open the commit message editor.
   - Run `git merge --abort` to return to pre-merged state at any time

# Git Rebase

- **Rebase rewrites history** by moving your entire feature branch so it begins at the tip of the main branch.

Before Rebase

```sh
     C---D---E feature (source)
    /
A---B---F---G---H main (target)
```

After Rebase

```sh
                  C'---D'---E' feature (source)
                 /
A---B---F---G---H main (target)
```

> C, D, and E get brand new commit hashes C', D', and E' because their base history changed

## Rebase Conflicts

If Git hits a conflict during a rebase, the workflow is different from a merge:

1. Git pauses at the **specific commit** that caused the conflict
2. You fix the conflict and remove markers
3. Run `git add <file>`
4. Run `git rebase --continue`
5. **Crucial Difference:** If your branch has multiple commits, Git might pause again at the next commit. You repeat this loop until done
6. If it gets too messy, abort anytime with `git rebase --abort`

> **Only Rebase Private Work**: Only rebase local branches or feature branches where you are the only developer.

## Push after a Rebase

Because `git rebase` rewrites commit history hashes, a standard `git push` will be blocked by GitHub. You must force the push.

1. Do not run `git push origin <branch> --force`
   - Overwrites the remote branch blindly.
   - If a teammate pushed commits to your branch while you were working, it deletes their work permanently.

2. Run `git push origin <branch> --force-with-lease`
   - Checks if the remote branch has new commits from other people first.
   - If someone else pushed code, Git blocks the push and saves you from deleting their work.

# Squash and Merge

- Git takes all the commits from the source branch, condenses them into a single new commit, and appends it to the target branch.
- Linear history without a merge commit

Before Merge

```sh
    C---D---E feature (source)
   /
A---B---F---G---H main (target)
```

After Merge

```sh
    C---D---E feature (source)
   /
A---B---F---G---H---------I main (target)
                        (I = C+D+E combined)
```

- Start the process

```sh
git merge --squash feature
```

There are 2 cases possible:

1. **Auto-Merge Success**: If Git can combine the changes without overlapping edits, it stages all the modifications automatically but does not create the final commit. Run `git commit` to finalize the single, squashed commit

2. **Merge Conflict**: If Git encounters overlapping changes between the source branch and the target branch, it pauses the process, leaves the files modified with conflict markers, and asks you to resolve them
   - Remove the conflict markers in all affected files.
   - Run `git add <file>` to stage each resolved file.
   - Once all files are staged, run `git commit` to finalize the single, squashed commit.

## Popular Strategies

**Rebase**: You deal with painful, repetitive conflict resolving commit-by-commit. The reward is a perfectly straight, linear history for the reviewer.

**Merge** : You resolve conflicts exactly once in a single pass. It creates clutter, but always prefer this if team does not strictly enforce linear history.

**Squash and Merge**: Bundles all your branch commits into one single commit upon merging.
