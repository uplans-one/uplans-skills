# uplans-skills

Agent skills for the services of [uplans.one](https://uplans.one), in the open [Agent Skills](https://agentskills.io) format: one folder per skill with a `SKILL.md`. They work in Claude and in other tools that read the format, such as Codex, GitHub Copilot, Cursor and Gemini CLI.

## Skills

| Skill | What it is for |
| --- | --- |
| [`uplans-engineering-intelligence`](skills/uplans-engineering-intelligence/SKILL.md) | Using the Uplans Engineering Intelligence MCP server: finding what a released norm says, looking up catalogue codes, terms and rules, checking a designation, and citing the exact norm, edition, revision and page. Never a compliance verdict. |

The skills hold instructions only: no code, no norm text, no credentials.

## Connect the service

The service is at version 1.0.1. Access is on request at info@uplans.one; there is no self-registration. It is in a public validation phase, free of charge. Terms of use: https://uplans.one/nutzungsbedingungen/. The service is listed in the official MCP Registry as `one.uplans/engineering-intelligence`.

Address: `https://mcp.uplans.one/mcp`. Sign-in is OAuth with your Uplans account, PKCE, no client secret. Each assistant has its own client ID:

| Assistant | Where | Client ID |
| --- | --- | --- |
| Claude (claude.ai, desktop, mobile) | Settings, Connectors, add custom connector, advanced settings | `2c1pd68pmt0aka4usq484ulslv` |
| ChatGPT | Settings, Connectors (developer mode), new connector, OAuth | `7thojk5qgh0heuvc6fvv43uf6a` |
| Grok (grok.com) | Connectors, New Connector, Custom; token method "none (PKCE only)" | `220thggtobbteca5c99gijftuf` |
| Claude Code | `claude mcp add --transport http --client-id 7d5o2uoehmthq6kc6uffuldn3a --callback-port 8765 uplans https://mcp.uplans.one/mcp`, then `/mcp` to sign in | `7d5o2uoehmthq6kc6uffuldn3a` |
| Google Antigravity | `mcp_config.json`: a remote server with the address above and this client ID; sign in when Antigravity asks | `4tf0qiqp95l9qdrsaoqn9sulih` |
| VS Code (GitHub Copilot, agent mode) | Command palette: "MCP: Add Server…", HTTP, the address above, user configuration; at Start, enter this client ID and leave the secret empty | `5ctrdtefrqifhg5gr9ald0jp8` |
| Grok Build | Add the server with the address above, the client ID of Claude Code and the callback `http://localhost:8787/callback` | `7d5o2uoehmthq6kc6uffuldn3a` |

Leave the client secret empty and let the assistant read the sign-in addresses from the server. Claude Code needs its command line first, see https://code.claude.com/docs/en/setup; open a new terminal window after installing it. After a new version of the service, refresh the connection so that the assistant sees new tools. Antigravity's model needs a Google Cloud project ID with the Agent Platform API enabled, or a Gemini API key; the Uplans service needs neither. VS Code signs in through `https://vscode.dev/redirect`; if the browser shows `redirect_mismatch`, close it and let VS Code try the other way. Codex needs its own sign-in client, which is being added.

## Plugin

This repository is also a plugin for Claude Code, Codex and Grok Build: the skill in `skills/` and the server in `.mcp.json`, with manifests in `.claude-plugin/` and `.codex-plugin/`. It holds no key.

- **Claude Code:** `/plugin marketplace add uplans-one/uplans-skills`, then `/plugin install uplans@uplans`. Then `/mcp` to sign in.
- **Codex and Grok Build:** only the skill works for now; their sign-in clients for the server are still to come.
- **Skill only:** copy `skills/uplans-engineering-intelligence/` to the skills directory your tool reads (for example `~/.claude/skills/`, `~/.codex/skills/` or `.github/skills/`). In Claude, if the connector is added, the skill comes from the server itself.

## Licence

MIT, see [LICENSE](LICENSE). The licence covers the text of the skills in this repository only, not the Uplans service and not the content of any norm.

## Source

The skill text is kept in step with the copy the server hands out (`skills/` in the service's repository). Changes are made there first.
