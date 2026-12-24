These commands assume the following:

1. `<remote>` is origin (production may use different remote like upstream, deploy, backup)
2. `<branch>` is main (production may use different branch like dev, `feature/`, `hotfix/`)

## Initial Git setup

Initialize local git repository

```sh
git init
```

Setup author identify for git commits

```sh
git config --global user.name <github-username>
git config --global user.email <github-email>
```

Configure git credential manager [here](https://tinyurl.com/yuv7vfn9)

```sh
git-credential-manager configure
```

Verify

```sh
git config --global --list
```

Generate an SSH key and save to file (refer man page)

```sh
ssh-keygen -t ed25519 -C "<comment>" -f ~/.ssh/github
```

Start the ssh agent

```sh
eval "$(ssh-agent -s)"
```

Add SSH key to SSH agent

```sh
ssh-add /home/<username>/.ssh/id_ed25519
```

Add public key to Github > Settings > Developer Settings > SSH keys

```sh
cat /home/<username>/.ssh/id_ed25519
```

> Enable VS Code Github authentication using `github.gitAuthentication`

### Stage

- Push changes from working directory to staging area

| Command          | Description                                        |
| ---------------- | -------------------------------------------------- |
| `git add <file>` | Adds a single Untracked, Modified or Deleted file. |
| `git add -A`     | Add all Untracked, Modified or Deleted files.      |

### Commit

- Save a local snapshot

| Command                                  | Description                                  |
| ---------------------------------------- | -------------------------------------------- |
| `git commit`                             | Open editor for commit message               |
| `git commit -m "info"`                   | Add commit message in single line            |
| `git commit --amend -m "new commit msg"` | update the latest commit (if you didnt push) |

### Git Stash

- Temporarily save Uncommitted(tracked) changes

| Command                        | Description                                                        |
| ------------------------------ | ------------------------------------------------------------------ |
| `man git-stash`                | Read the manpage                                                   |
| `git stash`                    | Same as `git stash push`. Stashes both staged and unstaged changes |
| `git stash save "message"`     | Custom message to identify the stash                               |
| `git stash lists`              | List all stashes in your repository                                |
| `git stash pop`                | Apply changes of most recent stash and remove it from stash        |
| `git stash pop [stash_name]`   | Apply changes of a specific stash and remove it from the stash     |
| `git stash apply`              | Apply changes of most recent stash but keep it in stash            |
| `git stash apply [stash_name]` | Apply changes of a specific stash but keep it in stash             |
| `git stash drop [stash_name]`  | Remove a stash                                                     |
| `git stash clear`              | Remove all stashes                                                 |
| `git stash -u`                 | Include Untracked files in the stash                               |
| `git stash -a`                 | Includes Staged, Unstaged, Untracked and ignored files in stash    |

### Git Diff

- Display changes between commits, etc.

| Command                             | Description                                                   |
| ----------------------------------- | ------------------------------------------------------------- |
| `git diff`                          | Compare working directory with staging area                   |
| `git diff <file>`                   | Display unstaged changes of a file                            |
| `git diff --cached`                 | Compare staging area with HEAD commit                         |
| `git diff HEAD`                     | Compare working directory with HEAD commit                    |
| `git diff <branch1> <branch2>`      | Compare the the latest commits of `<branch1>` and `<branch2>` |
| `git diff origin/<branch> <branch>` | Compare local and remote changes of specific branch           |

### Git Log

- View commit history

| Command                                      | Description                                       |
| -------------------------------------------- | ------------------------------------------------- |
| `git log`                                    | Detailed commit logs                              |
| `git log --oneline`                          | Concise commit logs                               |
| `git log --graph`                            | Current branch visualization                      |
| `git log <branch1> <branch2> `               | Commits on `<branch2>` not present in `<branch1>` |
| `git log --oneline --graph --decorate --all` | Ultimate visualization                            |

### Git Remove

- Remove tracked files from staging area and working directory

| Command                    | Description                            |
| -------------------------- | -------------------------------------- |
| `git rm <file>`            | Delete `<file>` and stage the deletion |
| `git rm -r <dir>`          | Delete `<dir>` and stage the deletion  |
| `git rm --cached <file>`   | Make `<file>` untracked                |
| `git rm -r --cached <dir>` | Make `<dir>` untracked                 |

### Git Restore

- Restore files to working directory or staging area
- Only restores changes which have **not been committed**

| Command                            | Description                                                                |
| ---------------------------------- | -------------------------------------------------------------------------- |
| `git restore <file>`               | Discard unstaged changes and restore `<file>` to the state of staging area |
| `git restore .`                    | Restore all files to state of last commit                                  |
| `git restore --staged <file>`      | Move `<file>` from staging to working directory                            |
| `git restore --staged .`           | Move all files from staging to working directory                           |
| `git restore --source=<id> <file>` | Restore `<file>` to state of specific commit `<id>`                        |

### Git Reset

- Move current branch pointer to specific state

| Command                  | Description                                                                    |
| ------------------------ | ------------------------------------------------------------------------------ |
| `git reset --soft <id>`  | Move the HEAD pointer to specified `<id>` and stage your changes               |
| `git reset --mixed <id>` | Default. Move the HEAD pointer to specified `<id>` without staging the changes |
| `git reset --hard <id>`  | Move HEAD and discard all uncommitted changes                                  |

### Git Branch

- After creating a new branch from current, it starts off as an exact copy of your current branch unless specified

| Command                        | Description                                        |
| ------------------------------ | -------------------------------------------------- |
| `git branch`                   | List all branches in local repository              |
| `git branch <branch>`          | Create a `<branch>` pointing to HEAD               |
| `git branch -d <branch>`       | Delete local branch                                |
| `git branch -D <branch>`       | Forcefully delete local branch                     |
| `git push origin -d <branch>`  | Delete a branch on remote repository               |
| `git branch -m <branch>`       | Rename current local branch to `<branch>`          |
| `git branch -m <old> <branch>` | Rename `<old>` branch to `<branch>`                |
| `git branch -a`                | Lists all local and remote branches                |
| `git branch -vv`               | Lists the upstream (if any) for all local branches |
| `git branch -u origin/<name>`  | Set upstream branch for current local branch       |

### Git Switch

- Switch git branches

| Command                             | Description                                                                                                                                                                        |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `git switch <branch>`               | Switch to `<branch>`. If the branch doesn't exist locally but exists on the remote, git automatically creates the local branch, sets up tracking to the remote, and switches to it |
| `git switch -c <branch>`            | Create a new branch from the current and switch to it                                                                                                                              |
| `git switch -c <branch1> <branch2>` | Create `<branch1>` using the starting point of `<branch2>` and move your HEAD there                                                                                                |

### Git Remote

- Manage set of tracked repositories

| Command                             | Description                                     |
| ----------------------------------- | ----------------------------------------------- |
| `git remote -v`                     | Lists all existing remote                       |
| `git remote add <remote> <url>`     | Adds a new `<remote>` to the repository `<url>` |
| `git remote set-url <remote> <url>` | Updates existing remote repository url          |
| `git remote show <remote>`          | Displays detailed information about a remote    |

### Git Clone

- Clone a git repository

| Command                                             | Description                                        |
| --------------------------------------------------- | -------------------------------------------------- |
| `git clone <url>`                                   | Clone remote repo into a dir with same name        |
| `git clone <url> <dir>`                             | Clone remote repo into custom `<dir>`              |
| `git clone -b <branch> --single-branch <url> <dir>` | Clone a specific branch and complete ignore others |
| `git clone --depth 1 <url> <dir>`                   | Shallow clone to pull only the latest commit       |

### Git Fetch

- Fetch the changes from remote repository

| Command                         | Description                                             |
| ------------------------------- | ------------------------------------------------------- |
| `git fetch origin`              | Fetch changes from origin                               |
| `git fetch origin <branch>`     | Fetch changes from specific branch on origin            |
| `git fetch --prune`             | Fetch changes from remote and delete ref (dead braches) |
| `git diff HEAD origin/<branch>` | View code line changes from remote not present locally  |
| `git log HEAD origin/<branch>`  | View commits from remote not present locally            |

### Git Merge

- Merge changes of divergent branches

1. Switch to target branch
2. Pull latest changes using `git pull`
3. Merge source branch using below commands

| Command                        | Description                                                |
| ------------------------------ | ---------------------------------------------------------- |
| `git merge <branch>`           | Fast forward merge if possible else create three way merge |
| `git merge <branch> --ff`      | Fast forward merge if possible else create three way merge |
| `git merge <branch> --no-ff`   | Create a merge commit even if no divergent histories       |
| `git merge <branch> --ff-only` | Only merge if a clean `--ff` is possible                   |
| `git add <file>`               | Add files to staging area after removing conflict markers  |
| `git merge --continue`         | Continue merge after adding files to staging area          |

### Git Pull

- Fetch and Merge changes from remote repository to current branch
- Run `git config --global pull.rebase false` to force merge over rebase
- Run `git config --global pull.ff true` to use ff if possible else resolve merge
- Below commands assume you use above global settings

| Command                                            | Description                                                 |
| -------------------------------------------------- | ----------------------------------------------------------- |
| `git pull origin <branch>`                         | `git fetch` and `git merge`                                 |
| `git pull origin <branch> --rebase`                | `git fetch` and `git rebase`                                |
| `git pull origin <branch> --no-rebase`             | `git fetch` and `git merge`                                 |
| `git pull origin <branch> --ff`                    | (default) Fast forward if possible else create merge commit |
| `git pull origin <branch> --ff-only`               | Fast forward if possible else do nothing                    |
| `git pull origin <branch> --no-ff`                 | Force a merge commit even if ff is possible                 |
| `git pull origin <branch> --dry-run`               | Simulate pull process                                       |
| `git pull origin main --allow-unrelated-histories` | Merge two seperate codebases into single repository         |

> If working alone, we can use git rebase, if with team, always use git merge

### Git Push

- Upload local repositry changes to remote repository

| Command                                       | Description                                                   |
| --------------------------------------------- | ------------------------------------------------------------- |
| `git push origin <branch>`                    | Push local changes to remote repository                       |
| `git push origin master --force`              | Force push local changes to remote, overwrites remote history |
| `git push origin <branch> --force-with-lease` | Safe way to force push after a rebase                         |
| `git push origin <branch1>:<branch2>`         | Push local committed changes of `<branch1>` to `<branch2>`    |
| `git push -u origin <branch>`                 | Push local changes to remote and set upstream branch          |
| `git push origin -d <branch>`                 | Delete branch on remote repository                            |
