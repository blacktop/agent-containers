Run `agentrinse audit --no-state --providers claude,codex,gemini` inside the
container to inspect the agent state mounted in your workspace. AgentRinse
configuration and recovery records have their own volumes and survive a rebuild.
