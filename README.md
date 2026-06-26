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

That's it. No installation, no dependencies, no package, no runtime. DOX is just a Markdown instruction for AI agents.

It works with any AI agent that supports AGENTS.md files, including Codex, Claude Code, OpenCode, and similar tools.

No AGENTS.md yet? Copy the file into your project root. The agent will see these instructions and will start building the DOX tree.

For an existing project, you can tell your agent: `Initialize DOX tree for this project now.` It will create all the child AGENTS.md files and indexes.

## Related tools

DOX is a plain Markdown convention — no runtime, no package, no integration code. The following tools work well alongside it. Each is independent; none is required.

### Hermes Agent

[Nous Research](https://nousresearch.com/) · [docs](https://hermes-agent.nousresearch.com/docs) · [github](https://github.com/NousResearch/hermes-agent)

A self-improving AI agent with a built-in learning loop. Reads any `AGENTS.md` it finds in the working directory, so DOX drops in as-is.

- **Personality**: defined by `~/.hermes/SOUL.md` — slot #1 in the system prompt. This repo ships a pragmatic-engineer example at `SOUL.md` (1034 bytes)
- **Prompt harness**: built in three tiers in `agent/prompt_builder.py` — stable identity, context files, and volatile memory/profile/timestamp blocks — so a DOX tree loads as a context tier, not a one-shot injection
- **Skills**: progressive disclosure — `skills_list` (~3k tokens) → `skill_view` → linked files. A DOX tree is small enough to fit the initial context tier
- **Toolset**: 70+ tools, 28 toolsets, MCP for extension

Install the personality from this repo:

```bash
cp ./SOUL.md ~/.hermes/SOUL.md   # global, follows you across projects
```

Hermes seeds a starter `SOUL.md` at `~/.hermes/SOUL.md` on first run if none exists; existing files are never overwritten. Edit with `nano ~/.hermes/SOUL.md` and start a new session to pick up changes.

### Ponytail

[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

A "lazy senior developer" persona plugin for AI coding agents. Reduces code output ~54% on average (up to 94%) on benchmarked tasks without breaking safety.

- **Install for Hermes**: `hermes plugins install DietrichGebert/ponytail --enable`
- **Decision ladder**: skip if YAGNI → reuse existing code → stdlib → native platform → installed dep → one-liner → minimum that works
- **Philosophy**: "Lazy about the solution, never about reading" — YAGNI applies to writing code, not to validation, error handling, security, or accessibility
- **Compatibility with DOX**: orthogonal. Ponytail governs what the agent writes; DOX governs what the agent reads first. Using both means the agent reads the doc tree (DOX) before deciding what code is worth writing (Ponytail)

### code-review-graph

[tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph)

An MCP server that builds a structural map of a repo via Tree-sitter, so AI assistants read only the blast radius of changed files instead of the whole codebase.

- **Reported token reduction**: median ~82x (range 38x–528x) per question vs. whole-corpus reads
- **Reported impact accuracy**: ~0.71 average F1 against graph-derived ground truth
- **Install**: `pip install code-review-graph && code-review-graph install`
- **Compatibility with DOX**: complementary. DOX gives the agent a doc tree to traverse; code-review-graph gives the agent a code graph to traverse. The two traversals answer different questions (what are the rules here? vs. what code does this change touch?) and both shrink context

## Credits

<p align="center">
  Created by <strong><a href="https://www.agent-zero.ai/">Agent Zero</a></strong><br>
  Open-source agentic AI framework<br>
  <a href="https://www.agent-zero.ai/">Website</a> · <a href="https://github.com/agent0ai/agent-zero">GitHub repository</a>
</p>
