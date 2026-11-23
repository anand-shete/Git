# Documentation

[Github Actions documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

## Setup up CD pipeline on AWS EC2

1. Generate a seperate SSH key for GitHub actions

```sh
ssh-keygen -t ed25519 -C "github-actions-key" -f ~/.ssh/github_actions_key
```

2. Add the public key to `~/.ssh/authorized_keys` file on EC2 instance

```sh
cat ~/.ssh/github_actions_key
```

3. Add the private key to GitHub secrets

- Project Repository > Settings > Secrets and variables > Actions > New repository secret
- Note that you need to update secrets if EC2 server IP changed

  `EC2_SSH_KEY`: Private key used by github actions runner to ssh into EC2
  `EC2_USER`: SSH username for your EC2 instance (eg. ubuntu)
  `EC2_HOST`: Public IP address or DNS on EC2 instance

4. Add `deploy.sh` to your project and verify path to script is correct inside `.yml` config file

5. Commit and push the changes

6. Setup `.env` file on EC2 once after successfull push, then execute deploy.sh on server manually
   For all subsequent pushes, the deployment pipeline will automatically update code keeping `.env` file intact
