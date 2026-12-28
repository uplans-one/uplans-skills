# uplans-skills

Agent skills for the services of [uplans.one](https://uplans.one), in the open [Agent Skills](https://agentskills.io) format: one folder per skill with a `SKILL.md`. They work in Claude and in other tools that read the format, such as Codex, GitHub Copilot, Cursor and Gemini CLI.

## Skills

| Skill | What it is for |
| --- | --- |
| [`uplans-engineering-intelligence`](uplans-engineering-intelligence/SKILL.md) | Using the Uplans Engineering Intelligence MCP server: finding what a released norm says, looking up catalogue codes, terms and rules, checking a designation, and citing the exact norm, edition, revision and page. Never a compliance verdict. |

The skills hold instructions only: no code, no norm text, no credentials.

## Use

- **Claude:** if the Uplans connector is added, Claude gets the skill from the server itself. Otherwise download the folder as a ZIP and add it as a skill in Claude.
- **Claude Code:** copy the folder to `~/.claude/skills/` or to `.claude/skills/` in a project.
- **Other tools:** copy the folder to the skills directory the tool reads (for example `~/.codex/skills/` or `.github/skills/`).

The skill needs access to the MCP server at `https://mcp.uplans.one/mcp`. The service is at version 1.0.0. Access is on request at info@uplans.one; there is no self-registration. It is in a public validation phase, free of charge. Terms of use: https://uplans.one/nutzungsbedingungen/. The service is listed in the official MCP Registry as `one.uplans/engineering-intelligence`.

## Licence

MIT, see [LICENSE](LICENSE). The licence covers the text of the skills in this repository only, not the Uplans service and not the content of any norm.

## Source

The skill text is kept in step with the copy the server hands out (`skills/` in the service's repository). Changes are made there first.
