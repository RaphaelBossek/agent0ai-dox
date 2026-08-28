<p align="center">
  <img src="./banner.jpg" alt="DOX" width="100%">
</p>

## How DOX works

DOX is a tiny AGENTS.md framework that gives an AI agent precise project context.

The agent keeps a hierarchy of AGENTS.md files as the project changes:

- root AGENTS.md contains project-wide instructions and the top-level index
- child AGENTS.md files contain local instructions for specific areas
- before any edit, the agent walks the docs tree from the root to the area it will touch
- the relevant docs give it exact local guidelines, so it does not edit blindly
- after meaningful changes, it updates the affected AGENTS.md files

The result is simple: traverse the docs, understand the local rules, make precise edits, keep the docs current. Less guessing. Less drift. Less "why did it touch that file?"

## How to use

1. Copy the contents of [AGENTS.md](./AGENTS.md?plain=1) into your project's AGENTS.md file.
2. Edit it for your project: set ownership, scope, work guidance, verification, and the child index.

That's it. No installation, no dependencies, no package, no runtime. DOX is just a Markdown instruction for AI agents.

It works with any AI agent that supports AGENTS.md files, including Codex, Claude Code, OpenCode, Hermes, and similar tools.

No AGENTS.md yet? Copy the file into your project root. The agent will see these instructions and will start building the DOX tree.

For an existing project, you can tell your agent: `Initialize DOX tree for this project now.` It will create all the child AGENTS.md files and indexes.

## What ships in this repo

- `AGENTS.md` — the DOX framework contract and root rail. This is the file you copy.
- `SOUL.md` — a pragmatic-engineer personality example, structured for tools that load a persona file from a global home directory (see [Hermes Agent personality & SOUL.md](https://hermes-agent.nousresearch.com/docs/user-guide/features/personality)).

## Recommended pairings

These are the tools and conventions DOX works best with. Each is independent; none is required.

### Hermes Agent

[Nous Research](https://nousresearch.com/) · [docs](https://hermes-agent.nousresearch.com/docs) · [github](https://github.com/NousResearch/hermes-agent)

A self-improving AI agent with a built-in learning loop. Reads any `AGENTS.md` it finds in the working directory, so DOX drops in as-is.

- **Personality (`SOUL.md`)**: the agent's primary identity, loaded from `HERMES_HOME` (typically `~/.hermes/SOUL.md`) into slot #1 of the system prompt. See [Personality & SOUL.md](https://hermes-agent.nousresearch.com/docs/user-guide/features/personality) for how identity, AGENTS.md, and the `/personality` overlay relate. This repo ships a pragmatic-engineer example at `SOUL.md` (1034 bytes) that you can drop in as your baseline.
- **Context files (`AGENTS.md`)**: see [Context Files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files). Hermes loads `AGENTS.md` in two phases that match the DOX contract exactly:
  1. **Directory chain at startup** — in a git repo, the `AGENTS.md` at the git root and at every directory down to the cwd are merged into the system prompt, with deeper files later so more specific guidance wins. Outside a git repo, only the cwd is checked.
  2. **Progressive subdirectory discovery** — as the agent reads files in subdirectories during the session, their `AGENTS.md` is injected at the moment it becomes relevant. Each directory is checked at most once, and the hint also walks up parents. This is what makes a child DOX doc load "just in time" without bloating the system prompt.
  All context files are security-scanned for prompt injection before inclusion and head/tail-truncated if they exceed `context_file_max_chars`.
- **Skills**: progressive disclosure — `skills_list` → `skill_view` → linked files. A DOX tree is small enough to fit the initial context tier.
- **Toolset**: 70+ tools, 28 toolsets, MCP for extension.

Install the personality from this repo:

```bash
cp ./SOUL.md ~/.hermes/SOUL.md   # global, follows you across projects
```

Hermes seeds a starter `SOUL.md` at `~/.hermes/SOUL.md` on first run if none exists; existing files are never overwritten. Edit with `nano ~/.hermes/SOUL.md` and start a new session to pick up changes.

### tirith

[sheeki03/tirith](https://github.com/sheeki03/tirith) · [tirith.sh](https://tirith.sh)

Terminal security gate for developers and AI agents. Intercepts shell commands, pasted content, and AI config/skill files for homograph URLs, pipe-to-shell, ANSI injection, obfuscated payloads, data exfiltration, and known-malicious packages before they execute.

DOX projects that ship a `.claude/`, `.cursor/`, or similar AI agent configuration **should run tirith alongside the agent**:

- `tirith scan` checks AI config files (`.cursorrules`, `CLAUDE.md`, `.claude/`, `mcp.json`, etc.) for prompt injection, hidden Unicode, and unsafe MCP server declarations
- `tirith mcp lock` / `tirith mcp verify` capture and gate the MCP surface so a DOX doc change cannot quietly widen the agent's tool trust
- the shell hook warns or blocks destructive, exfiltrating, or homograph commands before the agent runs them

`tirith` is recommended by the DOX root contract: see the "Agent harness protected by tirith" rule in [AGENTS.md](./AGENTS.md?plain=1).

### codebase-memory-mcp

A code knowledge graph MCP server that lets the agent find functions, classes, routes, and variables by pattern, trace call paths, and read snippets without re-reading the whole codebase.

- **Preferred over grep/glob** for code discovery. See the "Codebase Knowledge Graph" section in [AGENTS.md](./AGENTS.md?plain=1) for the priority order: `search_graph` → `trace_path` → `get_code_snippet` → `query_graph` → `get_architecture`
- **Compatibility with DOX**: complementary. DOX gives the agent a doc tree to traverse (what are the rules here?); codebase-memory-mcp gives the agent a code graph to traverse (what does this change touch?). The two traversals answer different questions and both shrink context. Falls back to grep/glob for string literals, error messages, and non-code files

## Interoperability

DOX is a plain Markdown convention — it composes with the tools below. Each is independent; none is required.

### Ponytail

[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

A "lazy senior developer" persona plugin for AI coding agents. Reduces code output ~54% on average (up to 94%) on benchmarked tasks without breaking safety.

- **Install for Hermes**: `hermes plugins install DietrichGebert/ponytail --enable`
- **Decision ladder**: skip if YAGNI → reuse existing code → stdlib → native platform → installed dep → one-liner → minimum that works
- **Philosophy**: "Lazy about the solution, never about reading" — YAGNI applies to writing code, not to validation, error handling, security, or accessibility
- **Compatibility with DOX**: orthogonal. Ponytail governs what the agent writes; DOX governs what the agent reads first. Using both means the agent reads the doc tree (DOX) before deciding what code is worth writing (Ponytail)

## Credits

<p align="center">
  Created by <strong><a href="https://www.agent-zero.ai/">Agent Zero</a></strong><br>
  Open-source agentic AI framework<br>
  <a href="https://www.agent-zero.ai/">Website</a> · <a href="https://github.com/agent0ai/agent-zero">GitHub repository</a>
</p>
