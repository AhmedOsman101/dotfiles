# Tools

- id: tools-002
  date: 2026-11-20
  tags: [opencode,v2,claude-code,compatibility,skills,commands,agents,instructions]
  fact: OpenCode V2 compatibility: auto-discovers AGENTS.md (native), CLAUDE.md only as fallback when no AGENTS.md in that dir, and .claude/skills + .agents/skills as project skills (IDs are path-derived; `name:` frontmatter is display-only; needs `description` to be advertised; `allowed-tools` is ignored). It does NOT discover .claude/commands or .claude/agents — use .opencode/commands and .opencode/agents. Port Claude permissions/MCP via opencode.json(c) `permissions` and `mcp.servers`; load extra docs via `instructions`.

- id: tools-001
  date: 2026-11-26
  tags: [mcp-qemu-vm, multi-vm, opencode, lazy-connection]
  fact: qemu-multi MCP is loaded with 36 tools, each accepting `vm` (default 'voidlinux' via VM_NAME). Fixed startup crash when VM is off: lifespan no longer connects eagerly; activate_vm() connects lazily and returns a clean error with 'virsh -c qemu:///system start <vm>' hint. Verified: project_list works while voidlinux is shut off, ssh_execute returns the friendly error and server stays alive. Config: ~/.config/mcp-qemu-vm/vms.json (voidlinux, win11).
