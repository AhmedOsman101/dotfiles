# Tools

- id: tools-001
  date: 2026-11-20
  tags: [mcp-qemu-vm, mcp-version, opencode]
  fact: mcp-qemu-vm at ~/programs/mcp-qemu-vm needed 'mcp[cli]<2' pinned in ~/.venvs/qemu-mcp (mcp 2.x removed mcp.server.fastmcp); resolved to mcp 1.30.0 and 'from mcp.server.fastmcp import FastMCP' now works. OpenCode MCP entry 'qemu-void' is configured; restart OpenCode after dependency changes to reload MCP servers.

- id: tools-002
  date: 2026-11-20
  tags: [opencode,v2,claude-code,compatibility,skills,commands,agents,instructions]
  fact: OpenCode V2 compatibility: auto-discovers AGENTS.md (native), CLAUDE.md only as fallback when no AGENTS.md in that dir, and .claude/skills + .agents/skills as project skills (IDs are path-derived; `name:` frontmatter is display-only; needs `description` to be advertised; `allowed-tools` is ignored). It does NOT discover .claude/commands or .claude/agents — use .opencode/commands and .opencode/agents. Port Claude permissions/MCP via opencode.json(c) `permissions` and `mcp.servers`; load extra docs via `instructions`.
