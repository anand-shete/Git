## Config files

System config file (if present) is located at `/etc/gitconfig`
Global config file for a specific user is located at `~/.gitconfig`
Local git config for a repository is located in current workdir in `~/.git`

## Clone URL

Below is format if https clone for private repository does not work

```sh
https://<USERNAME>:<YOUR_PAT>@github.com/<OWNER>/<REPOSITORY>.git
```

## Commit

A commit in Git is a snapshot of your project's files at a specific point in time.

## File states

1. **Untracked File**: A file in your project directory that has not yet been added to Git's tracking index

2. **Unstaged (Modified) File**: File contains new modifications that differ from the version in the staging area

3. **Staged (Index) File**: A file containing modifications that will be included in your next commit

## Git areas

**Working Directory**: The working directory (working tree) is the local folder on your computer where your project's files reside

**Staging Area (Index)**: The staging area (Index) in Git is an intermediate preview environment that holds a snapshot of changes you want to include in your next commit

**Local Repository**: A local repository is a hidden database on your own computer where Git stores your project's complete version history

**HEAD**: In Git, HEAD is a special reference pointer that determines your currently active state and checkout location in the repository like a "You Are Here" marker on a map

**Remote Repository**: A remote repository in Git is a version of your project that is hosted on the internet or a network somewhere

## Fork

In GitHub, a fork is a personal, server-side copy of another user's repository. It allows you to freely experiment with changes without affecting the original repository. The primary purpose of a fork is to propose changes back to the original project.

## Pull Request

After pushing changes to your fork, you use GitHub's interface to open a pull request (PR) to the original repository. The project maintainers can then review your proposed changes in an isolated environment before deciding whether to merge them into desired branch.

## GitHub Actions

GitHub Actions is a Continuous Integration/Continuous Delivery (CI/CD) platform that allows you to automate software development workflows directly within your GitHub repository. It enables developers to build, test, and deploy code automatically in response to specific events, such as code pushes or pull requests on machines known as runners.

## Remote

A shared, hosted copy of your project repository on a cloud platform (GitHub/GitLab) used for team collaboration. It is linked to your computer via a URL masked by a nickname which is usually `origin`

## SSH Agent

An SSH agent (`ssh-agent`) is a background program that securely holds your decrypted SSH private keys in memory so you do not have to re-enter your passphrase every time you connect to a server or push code

## SSH Agent Forwarding

SSH Agent Forwarding is a security mechanism that lets you use your local SSH keys to authenticate on a remote server—and from there, connect to other servers or services—without ever copying your private keys onto the remote machine
