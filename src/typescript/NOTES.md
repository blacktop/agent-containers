The template bind-mounts the host's `~/.gitignore_global` read-only. If you
do not have a global ignore file, run `touch ~/.gitignore_global` before
creating the container.

Run `agentrinse audit --no-state --json --providers claude,codex,gemini` inside the
container to inspect the agent state mounted in your workspace. AgentRinse
configuration and recovery records have their own volumes and survive a rebuild.
