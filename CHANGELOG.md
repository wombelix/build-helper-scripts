## v0.1.0 (2026-12-26)

### Feat

- **gha**: add reusable 'sftp-deploy' action
- **gha**: add reusable 'load-ssm-secrets' action
- **gh**: reusable 'git mirror' actions workflow
- add git-push-ssh.sh script for centralized SSH git operations
- **git-mirror**: add git.sr.ht to known hosts
- **git-mirror**: If commit is tagged, push it to remote as well
- **git-mirror**: Trust verified SSH keys from GitHub, Gitlab and Codeberg
- **git-mirror**: WIP, bash function to push git repo to mirror

### Fix

- **gh/mirror**: check out the scripts at the commit of the workflow
- **global**: correct Codeberg RSA host key and add ML-DSA host keys
- **git-mirror**: print the full argument error and return instead of exit
- **sftp-deploy**: reject lftp command separators in source and exclude
- **load-ssm-secrets**: always read with github-env format
- **git-mirror**: retry pushes, add ssh timeout and continue on failed remotes
- **gh/mirror**: don't use '.git' suffix for sr.ht
- **gh/mirror**: use 'github-env' with 'params2env'
- **gh/mirror**: create '.ssh' dir before using it
- **git-push-ssh**: issue in case of detached head
- correct variable name in set_ssh_git_known_hosts function
- **global**: set 700 instead of 600 to ~/.ssh dir
- **global**: ensure ~/.ssh dir exists
- **git-mirror**: Always push all tags
- **git-mirror**: Use hacky but so far reliable approach for git branch detection
- **git-mirror**: Simplify how git branch is identified
- **git-mirror**: remove 'git_mirror_set_ssh_known_hosts' call from 'git_mirror'
- **git-mirror**: 'read' returns 1, ensure script doesn't fail
- **git-mirror**: Drop unnecessary 'mv' command which cause script to fail
- **git-mirror**: Remove inherited return code logic, doesn't work
- **git-mirror**: sourcing of _post.sh cause script to stop
- **git-mirror**: Better error handling and messages, code cleanup

### Refactor

- simplify git-push-ssh function parameters and logic
- move SSH known hosts config to _global.sh for reusability
- **git-mirror**: Set vars only when parameters passed to function
