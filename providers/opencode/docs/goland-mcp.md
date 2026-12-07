# GoLand MCP for OpenCode

GoLand serves its IDE tools over MCP. The skills use it for the IDE inspections step (`style-gate` 4b and `developing-changes` step 6).

## Enable the server in GoLand

Open Settings, then MCP Server, and tick Enable MCP Server. The default port is 64422, and the streamable HTTP endpoint is `http://127.0.0.1:64422/stream`.

## Configure OpenCode

`providers/opencode/opencode.jsonc` already contains the server and its permissions. For a config that already exists, merge this by hand:

```jsonc
{
  "mcp": {
    "servers": {
      "goland": {
        "type": "remote",
        "url": "http://127.0.0.1:64422/stream",
        "oauth": false,
        "protocol": "legacy"
      }
    }
  },
  "permissions": [
    { "action": "goland_*", "resource": "*", "effect": "deny" },
    { "action": "goland_lint_files", "resource": "*", "effect": "allow" },
    { "action": "goland_get_file_problems", "resource": "*", "effect": "allow" },
    { "action": "goland_build_project", "resource": "*", "effect": "allow" }
  ]
}
```

- `oauth: false`: the server is local and has no OAuth.
- `protocol: legacy`: the server speaks the 2025-03-26 revision, so OpenCode skips the newer-revision probe.
- `permissions`: GoLand exposes about 80 tools (debugger, database, terminal, refactoring). The first rule denies them all, and the later rules allow the three inspection tools. The last matching rule wins, so the order matters.

This is the OpenCode V2 format. V1 used a different layout for servers and permissions.

## Verify

```bash
opencode mcp list
```

The output must show `goland  connected`. Then call the tool from Code Mode:

```javascript
await tools.goland.lint_files({ projectPath: "/path/to/repo", files: ["main.go"], timeout: 60000 })
```

An empty `{"items":[]}` is only meaningful after a probe file with a known warning has been reported. Create a file with an unused function, lint it, confirm the warning, and delete it with `rm`.

## Notes

- The project must be open in GoLand. Pass `projectPath` on every call, because several projects can be open at once.
- `install-global-skills.sh --provider opencode` copies the template over `~/.config/opencode/opencode.jsonc` without a backup. Local settings such as `plugins` and `providers` are replaced. Back the file up before running it.
- Claude Code may not load the server when a managed MCP allowlist is active. Call it over JSON-RPC with curl, as described in `skills/style-gate/SKILL.md` step 4b.
