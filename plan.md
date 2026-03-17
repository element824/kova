# Kova — Custom Copilot CLI Plugin

## Goal
Create a Copilot CLI plugin named **Kova** (repo: `element824/kova`) inspired by Anvil's evidence-first approach, enhanced with all 18 best practices covering token efficiency, skill utilization, backend/full-stack specifics, structural improvements, and safety.

## Approach
- Mirror Anvil's plugin structure: `plugin.json`, `.mcp.json`, `agents/kova.agent.md`
- Rewrite the agent prompt from scratch — not a fork, but inspired by the same architecture
- Add all 18 enhancements as native parts of the loop, not bolted-on additions

## Files to Create
1. `plugin.json` — plugin manifest
2. `.mcp.json` — MCP server config (Context7)
3. `agents/kova.agent.md` — core agent definition (~25-30KB)

## Todos
- create-plugin-manifest: Create plugin.json for element824/kova
- create-mcp-config: Create .mcp.json with Context7
- create-agent-prompt: Build the full kova.agent.md with all 18 enhancements
- init-git-repo: Initialize git repo, commit, and push to element824/kova
