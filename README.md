# AssayMark for Claude

A Claude plugin that looks up [AssayMark](https://ai-assaymark.ai)'s evidence-weighed risk
estimate for an MCP server (or other agent protocol server) before you connect it.

- **Connector** `assaymark`: the public, read-only MCP lookup at `https://ai-assaymark.ai/mcp`.
  No account needed. Tools: `search_servers`, `get_assessment`.
- **Skill** `check-mcp-server`: ask "is this MCP server risky?" or paste a server URL, and Claude
  looks it up and reports the tier, how certain the model is of it, the date and the notice below.

No scripts, hooks or local servers: the plugin only points Claude at the lookup.

## Install

**Claude Code**

```
/plugin marketplace add rob531/assaymark-claude-plugin
/plugin install assaymark@assaymark
```

**claude.ai / Cowork (personal):** Customize > Plugins > Add > add marketplace by URL
`https://github.com/rob531/assaymark-claude-plugin`, or upload a zip of `plugins/assaymark`.

**Team or Enterprise organizations:** Organization settings > Plugins & skills > Add >
Sync from GitHub with this repository. Your admin decides who gets it.

**Connector only:** add `https://ai-assaymark.ai/mcp` as a custom connector.

## Notice

Risk labels are automated heuristic estimations, not statements of fact, official
evaluations or security advice. A lower label does not mean a server is free of
vulnerabilities, and a higher label does not mean it is malicious.

Think an assessment is wrong? Use the dispute link on the server's AssayMark page.

## Licence

MIT, for the plugin files in this repository. The AssayMark service and its data are not
covered by this licence.
