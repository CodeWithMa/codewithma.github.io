---
date: 2026-07-28
title: "Loading secret environment variables on NixOS with sops-nix"
tags: ["nixos", "sops", "secrets", "github"]
---

After spending some time manually pushing and pulling changes made by my coding agent, I wanted the agent to handle that too.

## New GitHub bot account

First I created a new GitHub account that my agent will use.

The bot clones the public upstream repository and pushes its changes to its own fork. This lets the agent create branches without needing write access to the upstream repository.

The agent also opens the pull request against the upstream repository.
A classic token can do that.
A fine-grained token cannot contribute to a repository where the account is not a member, so that would not work.

## Get GitHub token

Open [GitHub's personal access token settings](https://github.com/settings/tokens) while logged in to the bot account and create a **classic** token.

### Scopes

These are the scopes I set up for the bot account:

- `public_repo`

`public_repo` gives the token read and write access to the public repositories the bot account can reach.
That covers the bot's fork and the upstream repository.
The bot account owns nothing else, so the scope stays small in practice.

I also set an expiration date, so the token does not live forever.

### Workflow files

A classic token needs the `workflow` scope to push changes to GitHub Actions workflow files.
I only need `public_repo` for this setup, so I left it out.

Without that scope a push that touches a workflow file is rejected:

``` shell
 ! [remote rejected] test/token-scope-check -> test/token-scope-check (refusing to allow a Personal Access Token to create or update workflow `.github/workflows/ci.yml` without `workflow` scope)
```

GitHub rejects the whole push, so the other files in the same commit do not get pushed either.
If the agent should also change workflow files, the token needs the `workflow` scope as well.

### Why not a fine-grained personal access token

Fine-grained tokens are more secure, but they have one limitation that matters here.

See [GitHub's fine-grained personal access token limitations](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#fine-grained-personal-access-tokens-limitations).

> Using fine-grained personal access token to contribute to public repos where the user is not a member.
>
> Using fine-grained personal access token to contribute to repositories where the user is an outside or repository collaborator.

The bot account is not a member of the upstream repository.
The only access I can give it is collaborator access, and that is listed as a limitation too.
So a fine-grained token cannot open a pull request on the upstream repository, no matter which permissions I grant it.

Classic tokens are not affected by this limitation.
With the `public_repo` scope the agent can push branches to the bot's fork and open pull requests against the upstream repository.
The bot account does not need any access to the upstream repository for that.

## Set up NixOS sops secret

Add the GitHub token as a sops secret.
See [my NixOS, sops-nix and age keys setup guide](https://codewithma.github.io/posts/2026-06-21-sops-nix-age-keys/) for how to do it.

For this setup, the secret contains shell variable assignments. For example, the plaintext structure inside the SOPS-encrypted `alice-env.yml` is:

``` yaml
alice-env: |
  GH_TOKEN='your-github-token'
```

The relevant part of my NixOS configuration is:

``` nix
sops.secrets."alice-env" = {
  sopsFile = ./secrets/alice-env.yml;
  owner = "alice";
};
```

Replace `alice` with your username. After rebuilding, the decrypted secret is available at `/run/secrets/alice-env`. Setting the owner allows that user to read it.

## Load environment secrets

My [zsh secret loader in `exports.zsh`](https://github.com/CodeWithMa/dotfiles-zsh-base/blob/dev/exports.zsh) sources the secret file. The relevant part is:

``` zsh
# Load secrets
if [[ -f /var/run/secrets/"${USER}"-env ]]; then
  set -a
  source /var/run/secrets/"${USER}"-env
  set +a
fi
```

`set -a` exports the assignments from the sourced file, and `set +a` turns that back off afterwards. On NixOS, `/var/run` points to `/run`.

The secret name is `<username>-env`, so the name of the secret file has to match the user.

The loader runs the secret file as shell code, so the file has to contain shell assignments and nothing else.
sops-nix creates it with mode `0400`, owned by the user, so only that user and root can read it.

My [`.zshrc`](https://github.com/CodeWithMa/dotfiles-zsh-base/blob/dev/.zshrc) loads `exports.zsh`, so the variables are available to processes launched from that interactive shell, including my coding agent.
The complete setup is in my [zsh dotfiles repository](https://github.com/CodeWithMa/dotfiles-zsh-base).

## Check status

Run `gh auth status` and check the output.

``` shell
github.com
  ✓ Logged in to github.com account <bot-account> (GH_TOKEN)
  - Active account: true
  - Git operations protocol: https
  - Token: ghp_************************************
  - Token scopes: 'public_repo'
  ! Missing required token scopes: 'repo', 'read:org'
  - To request missing scopes, run: gh auth refresh -h github.com
```

The missing scopes warning is about other `gh` commands.
`gh pr create` works with `public_repo`, but `gh pr edit` fails, because it uses the GraphQL API and GraphQL needs `read:org` to resolve the repository owner.

## Configure Git authentication

Exporting `GH_TOKEN` authenticates GitHub CLI, but does not by itself make `git push` use the token. From a shell where the token is loaded, configure Git to use GitHub CLI as its credential helper:

``` shell
gh auth setup-git --hostname github.com
```

The fork's push URL must use HTTPS, for example `https://github.com/CodeWithMaBot/REPO.git`. SSH remotes use SSH authentication instead. You can check the push URL with `git remote -v`.

The agent can now authenticate as the bot, push branches to its fork and open pull requests against the upstream repository.
