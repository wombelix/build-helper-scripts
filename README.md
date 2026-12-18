<!--
SPDX-FileCopyrightText: 2024-2026 Dominik Wombacher <dominik@wombacher.cc>

SPDX-License-Identifier: CC0-1.0
-->

# build helper scripts

<!-- markdownlint-disable MD013 -->
[![REUSE status](https://api.reuse.software/badge/github.com/wombelix/build-helper-scripts)](https://api.reuse.software/info/github.com/wombelix/build-helper-scripts)
[![Mirror](https://github.com/wombelix/build-helper-scripts/actions/workflows/mirror-self.yml/badge.svg)](https://github.com/wombelix/build-helper-scripts/actions/workflows/mirror-self.yml)
<!-- markdownlint-enable MD013 -->

## Table of Contents

* [Actions](#actions)
  * [pre-commit](#pre-commit)
  * [load-ssm-secrets](#load-ssm-secrets)
  * [sftp-deploy](#sftp-deploy)
* [Workflows](#workflows)
  * [mirror](#mirror)
* [Scripts](#scripts)
  * [git-mirror.sh](#git-mirrorsh)
  * [git-push-ssh.sh](#git-push-sshsh)
* [Source](#source)
* [Contribute](#contribute)
* [License](#license)

## Actions

### pre-commit

Runs [pre-commit](https://pre-commit.com) on the files a pull request
changes. It works only on `pull_request` events and fails with an
error on any other event. The checkout needs `fetch-depth: 0`.

The action has no inputs.

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  pre-commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: wombelix/build-helper-scripts/.github/actions/pre-commit@main
```

### load-ssm-secrets

Assumes the IAM role of the calling repository via GitHub OIDC and
runs `params2env read --format github-env`. The values from SSM
Parameter Store that the repository's `.params2env.yaml` lists are
written to `$GITHUB_ENV` and masked in the logs. The job needs
`id-token: write`.

| Input | Default | Description |
| ----- | ------- | ----------- |
| `aws_region` | `eu-central-1` | AWS region |
| `aws_account_id` | `992382418145` | AWS account ID |
| `role_name` | `GitHubOIDC-<repository-name>-ResourceAccess` | IAM role to assume |

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v7
  - uses: wombelix/build-helper-scripts/.github/actions/load-ssm-secrets@main
```

### sftp-deploy

Mirrors a local directory to an SFTP target with `lftp`. The
directory content on the target is replaced, remote files that do not
exist locally are deleted. The action expects the environment
variables `SFTP_SERVER`, `SFTP_USER` and `SFTP_PASSWORD`, for example
from [load-ssm-secrets](#load-ssm-secrets).

| Input | Default | Description |
| ----- | ------- | ----------- |
| `source` | required | Local directory to mirror |
| `exclude` | empty | Comma-separated `lftp --exclude` patterns |
| `delete_excluded` | `false` | Also delete excluded paths on the target |

`source` and `exclude` must not contain `;`, `&`, `|`, `>` or a
newline. lftp would read them as command separators or redirects.

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: wombelix/build-helper-scripts/.github/actions/load-ssm-secrets@main
  - uses: wombelix/build-helper-scripts/.github/actions/sftp-deploy@main
    with:
      source: ./public
```

## Workflows

### mirror

Reusable workflow that pushes the current branch and all tags to
GitLab, Codeberg and Sourcehut. It loads the SSH deploy key from SSM
Parameter Store with the IAM role
`GitHubOIDC-<repository-name>-ResourceAccess` and uses
[git-mirror.sh](#git-mirrorsh). The calling job needs
`id-token: write`.

| Input | Default | Description |
| ----- | ------- | ----------- |
| `mirror_gitlab` | `true` | Mirror to GitLab |
| `mirror_codeberg` | `true` | Mirror to Codeberg |
| `mirror_sourcehut` | `true` | Mirror to Sourcehut |
| `username` | `wombelix` | Username on the git forges |
| `aws_region` | `eu-central-1` | AWS region |
| `aws_account_id` | `992382418145` | AWS account ID |
| `mirror_key_ssm_path` | `/projects/_git-deploy-key/ssh-private-key-openssh` | SSM path of the SSH deploy key |

```yaml
on:
  push:
    branches: [main]

jobs:
  mirror:
    uses: wombelix/build-helper-scripts/.github/workflows/mirror.yml@main
    permissions:
      id-token: write
      contents: read
```

## Scripts

Both scripts are meant to be sourced from the directory that contains
them. Sourcing writes the pinned SSH host keys of GitHub, GitLab,
Codeberg and Sourcehut to `~/.ssh/git_known_hosts`. The working
directory must be a git repository when a function is called.

### git-mirror.sh

* `git_mirror <ssh-key> <remote-url>` pushes the checked out branch
  and all tags. Each push is tried up to three times.
* `git_mirror_many <ssh-key> <remote-url>...` calls `git_mirror` for
  each remote, continues after a failed remote and returns 1 if any
  failed.

```bash
source git-mirror.sh
git_mirror_many ~/.ssh/key git@gitlab.com:user/repo.git git@codeberg.org:user/repo.git
```

### git-push-ssh.sh

* `git_push_ssh <ssh-key> [remote-url] [push-options] [--tags]`
  pushes the checked out branch to `origin`. With a remote URL, the
  URL of `origin` is changed for the push and restored afterwards.
  With `--tags`, all tags are pushed too.

```bash
source git-push-ssh.sh
git_push_ssh ~/.ssh/key "" "-o skip-ci" --tags
```

## Source

The primary location is:
[github.com/wombelix/build-helper-scripts](https://github.com/wombelix/build-helper-scripts)

Mirrors are available on
[Codeberg](https://codeberg.org/wombelix/build-helper-scripts) and
[Gitlab](https://gitlab.com/wombelix/build-helper-scripts).

## Contribute

Pick the platform you prefer and are most comfortable with.

Provide feedback, open an issue or create a pull / merge request.

## License

Unless otherwise stated: `MIT`

All files contain license information either as a
`header comment` or a `corresponding .license` file.

[REUSE](https://reuse.software) from the [FSFE](https://fsfe.org/)
is implemented to verify license and copyright compliance.
