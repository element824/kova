# Kova — Custom Copilot CLI Plugin

## Goal
Create a Copilot CLI plugin named **Kova** (repo: `element824/kova`) — an evidence-first coding agent enhanced with token efficiency, skill utilization, backend/full-stack specifics, structural improvements, safety, and the Karpathy K1–K12 directives.

## Approach
- Standard Copilot CLI plugin layout: `plugin.json`, `.mcp.json`, `agents/kova.agent.md`
- Encode failure modes from Karpathy's Jan 26 2026 thread as enforced loop gates
- Use a SQL ledger as the single source of truth for verification

## Files
1. `plugin.json` — plugin manifest
2. `.mcp.json` — MCP server config (Context7)
3. `agents/kova.agent.md` — core agent definition with K1–K12 directives
4. `README.md` — public README
5. `index.html` / `style.css` — project landing page

## Todos
- create-plugin-manifest: Create plugin.json for element824/kova
- create-mcp-config: Create .mcp.json with Context7
- create-agent-prompt: Build the full kova.agent.md with all 18 enhancements
- init-git-repo: Initialize git repo, commit, and push to element824/kova
