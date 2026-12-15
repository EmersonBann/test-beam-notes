
2026-12-15

References in https://github.com/novaexperiment/nova-claude/tree/main/docs

## Notes
 
- Run `nova-claude` from a plain GPVM shell. Don't run `sl7-nova` first.. inside the sandbox the agent runs `sl7-nova` itself.
- My account's login reads `~/.bash_profile`, not `~/.bashrc` (as in github instructions). Anything the docs say to put in `~/.bashrc` goes in `~/.bash_profile` instead. I also put the alias line in `~/.bashrc`before I realised this.
- The docs' token example uses `ANTHROPIC_AUTH_TOKEN` (gateway). We are using a subscription token so the name is `CLAUDE_CODE_OAUTH_TOKEN`.
 
---
 
### Step 1: Check the sandbox image is on CVMFS
 
```
$ ls /cvmfs/singularity.opensciencegrid.org/novaexperiment/nova-claude:latest/usr/local/bin/
claude-bin  nova-agent  nova-claude  nova-claude-inner  nova-codex  nova-codex-inner
```
 
### Step 2: Add the `nova-claude` alias
 
Add a shortcut so `nova-claude` runs the launcher from CVMFS.
 
```
$ echo "alias nova-claude='/cvmfs/singularity.opensciencegrid.org/novaexperiment/nova-claude:latest/usr/local/bin/nova-claude'" >> ~/.bash_profile
```
 
Check, after a new login:
```
$ type nova-claude
nova-claude is aliased to `/cvmfs/singularity.opensciencegrid.org/novaexperiment/nova-claude:latest/usr/local/bin/nova-claude'
```
 
### Step 3: Credential (Claude subscription token)
 
#### Install Claude Code on laptop
Needed to make the token. Check whether it was already installed:
```
% claude --version
zsh: command not found: claude
```
Install with Anthropic's recommended installer:
```
% curl -fsSL https://claude.ai/install.sh | bash
✔ Claude Code successfully installed!
  Version: 2.1.347
  Location: ~/.local/bin/claude
⚠ ~/.local/bin is not in your PATH
```
Make the Mac look in `~/.local/bin` for commands. This only takes effect in **new** Terminal windows:
```
% echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```
Check, in a new window:
```
% claude --version
2.1.347 (Claude Code)
```
 
#### Make the token
On laptop, this signs in to the subscription in the browser and prints a token.
```
% claude setup-token
```
 
Store the token in a private file on the GPVM 
```
(umask 077; echo 'export CLAUDE_CODE_OAUTH_TOKEN=<token>' > ~/.nova-agent-env)
```
#### Load the token automatically at login
Loads the token file at every login.
```
$ echo '[ -r ~/.nova-agent-env ] && . ~/.nova-agent-env' >> ~/.bash_profile
```
### Step 4: Git identity
The launcher passes your host git name and email into the sandbox for commits.
```
$ git config --global user.name
(blank)
$ git config --global user.email
(correct GitHub email)
```
Left `user.name` unset at first. The step 10 dry run then warned that no git identity was configured, so the name was set in step 10b.

### Step 5: Empty test folder for the first try
Made a test folder. The agent can write only where it's started.
```
$ mkdir -p /exp/nova/data/users/$USER/claude-sandbox-test
$ cd /exp/nova/data/users/$USER/claude-sandbox-test
$ pwd
/exp/nova/data/users/ebannist/claude-sandbox-test
```

Check permissions
```
$ nova-claude --show-grants
project: /exp/nova/data/users/ebannist/claude-sandbox-test
this launch would grant:
    (project)  /exp/nova/data/users/ebannist/claude-sandbox-test
no grant history recorded for this project.
```
 
###  Step 6: Dry run
```
$ nova-claude --dry-run
nova-claude: auth=subscription token (CLAUDE_CODE_OAUTH_TOKEN)
nova-claude: no git identity configured; commits made in the sandbox will be attributed
nova-claude:   to ebannist@novagpvm06, not to your GitHub account. Fix it OUTSIDE the
nova-claude:   sandbox with:  git config --global user.email you@example.com
taskset -c 0 apptainer exec --containall --pid --cleanenv --no-privs -B /cvmfs:/cvmfs:ro -B /opt/jobsub_lite:/opt/jobsub_lite:ro -B /etc/condor:/etc/condor:ro -B /opt/encp:/opt/encp:ro -B /grid/fermiapp:/grid/fermiapp:ro -B /exp/nova/app/home/novasoft/ccache_cache:/exp/nova/app/home/novasoft/ccache_cache:rw -B /dev/fuse:/dev/fuse:ro -B /exp/nova/data/users/ebannist/claude-sandbox-test:/exp/nova/data/users/ebannist/claude-sandbox-test:rw -B \<session\ token\ dir\>:/run/nova-claude-token:ro -B \<MCP\ servers\>:/etc/claude-code/managed-mcp.json:ro --env-file \<env-file:\ 11\ vars\,\ values\ redacted\> --home /exp/nova/data/users/ebannist/nova-claude/home:/home/ebannist --hostname novagpvm06 --pwd /exp/nova/data/users/ebannist/claude-sandbox-test /cvmfs/singularity.opensciencegrid.org/novaexperiment/nova-claude:latest /usr/local/bin/nova-claude-inner --project /exp/nova/data/users/ebannist/claude-sandbox-test -- 
env-file would contain: CLAUDE_CODE_OAUTH_TOKEN NOVA_CLAUDE USER LOGNAME OTEL_EXPORTER_JAEGER_ENDPOINT NOVA_CLAUDE_GRANTS BEARER_TOKEN_FILE GIT_CONFIG_COUNT GIT_CONFIG_KEY_0 GIT_CONFIG_VALUE_0 KRB5CCNAME
```
 
#### 6b: Set the git name, then dry-run again
```
$ git config --global user.name "EmersonBann"
$ nova-claude --dry-run
nova-claude: auth=subscription token (CLAUDE_CODE_OAUTH_TOKEN)
taskset -c 0 apptainer exec --containall --pid --cleanenv --no-privs ... (same binds as above) ... --env-file <env-file: 13 vars, values redacted> ...
env-file would contain: CLAUDE_CODE_OAUTH_TOKEN NOVA_CLAUDE USER LOGNAME OTEL_EXPORTER_JAEGER_ENDPOINT NOVA_CLAUDE_GRANTS BEARER_TOKEN_FILE GIT_CONFIG_COUNT GIT_CONFIG_KEY_0 GIT_CONFIG_VALUE_0 GIT_CONFIG_KEY_1 GIT_CONFIG_VALUE_1 KRB5CCNAME
```

### Step 7: Real run
```
$ nova-claude
nova-claude: auth=subscription token (CLAUDE_CODE_OAUTH_TOKEN)
nova-claude: could not determine which key GitHub accepts; trying them in turn.
nova-claude:   (this may ask for more than one passphrase -- see the guide to avoid it)
nova-claude: ssh: authenticated to github.com as id_ed25519
nova-claude: bearer token valid for 99 minutes; refreshed automatically while the session runs
nova-claude: project=/exp/nova/data/users/ebannist/claude-sandbox-test testrel=none cpus=1 (0) mem=6G
nova-claude: image=/cvmfs/singularity.opensciencegrid.org/novaexperiment/nova-claude:latest
Welcome to Claude Code v2.1.346
(first-run theme picker)
```

Accepted some things with Enter
 
