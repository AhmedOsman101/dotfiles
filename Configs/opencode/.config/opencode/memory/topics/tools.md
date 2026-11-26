# Tools

- id: tools-002
  date: 2026-11-20
  tags: [opencode,v2,claude-code,compatibility,skills,commands,agents,instructions]
  fact: OpenCode V2 compatibility: auto-discovers AGENTS.md (native), CLAUDE.md only as fallback when no AGENTS.md in that dir, and .claude/skills + .agents/skills as project skills (IDs are path-derived; `name:` frontmatter is display-only; needs `description` to be advertised; `allowed-tools` is ignored). It does NOT discover .claude/commands or .claude/agents — use .opencode/commands and .opencode/agents. Port Claude permissions/MCP via opencode.json(c) `permissions` and `mcp.servers`; load extra docs via `instructions`.

- id: tools-001
  date: 2026-11-26
  tags: [mcp-qemu-vm, multi-vm, opencode, computer-use]
  fact: Multi-VM computer-use MCP: ~/programs/mcp-qemu-vm-multi/server.py (copy of upstream with every tool taking a `vm` argument, default from VM_NAME env). VM registry at ~/.config/mcp-qemu-vm/vms.json (voidlinux 192.168.122.187/othman; win11 192.168.122.163/Administrator - SSH-only, GUI tools are X11-only). Resolver falls back to `virsh domifaddr`. OpenCode MCP entry 'qemu-multi' enabled, 'qemu-void' disabled; restart OpenCode to load. Unmodified original server kept at ~/programs/mcp-qemu-vm. README at ~/programs/mcp-qemu-vm-multi/README-MULTI.md.
