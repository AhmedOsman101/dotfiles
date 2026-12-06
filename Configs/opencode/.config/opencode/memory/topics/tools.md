# Tools

- id: tools-002
  date: 2026-11-20
  tags: [opencode,v2,claude-code,compatibility,skills,commands,agents,instructions]
  fact: OpenCode V2 compatibility: auto-discovers AGENTS.md (native), CLAUDE.md only as fallback when no AGENTS.md in that dir, and .claude/skills + .agents/skills as project skills (IDs are path-derived; `name:` frontmatter is display-only; needs `description` to be advertised; `allowed-tools` is ignored). It does NOT discover .claude/commands or .claude/agents — use .opencode/commands and .opencode/agents. Port Claude permissions/MCP via opencode.json(c) `permissions` and `mcp.servers`; load extra docs via `instructions`.

- id: tools-001
  date: 2026-11-26
  tags: [mcp-qemu-vm, multi-vm, opencode, lazy-connection]
  fact: qemu-multi MCP is loaded with 36 tools, each accepting `vm` (default 'voidlinux' via VM_NAME). Fixed startup crash when VM is off: lifespan no longer connects eagerly; activate_vm() connects lazily and returns a clean error with 'virsh -c qemu:///system start <vm>' hint. Verified: project_list works while voidlinux is shut off, ssh_execute returns the friendly error and server stays alive. Config: ~/.config/mcp-qemu-vm/vms.json (voidlinux, win11).

- id: freehire-detail-fields
  date: 2026-12-06
  tags: [freehire-search,detail CLI,employment_type,deadline,skills_detail]
  fact: freehire-search `detail ... --format json` returns description, seniority, category, employment_type, salary (plus listing metadata) but no deadline or skills_detail field. Its employment_type extraction can be wrong (e.g. PostHog AI-trainer hit returned full_time while the description says 'Employment Type: Contract'; BairesDev returned full_time from the figurative phrase 'full-time problem solver'), so derive employment_type from explicit statements in the description and leave deadline null unless the posting states one.
