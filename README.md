# dev-standards

Personal engineering standards that travel with me. It is a Claude Code and Codex plugin, so Claude and Codex can apply the rules when they write or review code, and the rules are plain Markdown a person can read.

Skills: `sql-standards` (SQL Server), `csharp-standards` (C# and .NET), `angular-standards` (Angular and TypeScript) and `engineering-conventions` (existing conventions versus better options, proactive feedback, commit messages, pull request scope, comments, folder structure).

## Precedence

Each skill opens with a precedence rule: these standards win over a project's own written standards, with three limits (an explicit user instruction wins; rules enforced by tooling are followed and flagged; never pick a side silently). Where a project's document is stale, that is the cue to update it.

## Layout

```
.claude-plugin/plugin.json        Claude Code plugin manifest
.claude-plugin/marketplace.json   Claude Code marketplace entry
.codex-plugin/plugin.json         Codex plugin manifest
.agents/plugins/marketplace.json Codex plugin catalog
skills/sql-standards/SKILL.md     SQL Server rules, with the reason for each
skills/csharp-standards/SKILL.md  C# and .NET rules
skills/angular-standards/SKILL.md Angular and TypeScript rules
skills/engineering-conventions/SKILL.md  Language-agnostic conventions
```

## Use it in any project

Install as a Claude Code plugin (works in every repo once installed):

```
/plugin marketplace add jakehayes12798/dev-standards
/plugin install dev-standards@jakehayes12798-standards
```

Add the Codex plugin marketplace from the repository:

```
codex plugin marketplace add jakehayes12798/dev-standards
```

Then open Codex's plugin browser with `/plugins`, find **dev-standards**, and select **Install**. Start a new chat to use the skills. The plugin packages the same `skills/` directory for both Claude Code and Codex.

The repo is private, so the machine needs GitHub access to it (`gh auth login`).

Other ways to reference it from a repo:

- **Import into a repo's `CLAUDE.md`:** clone this repo to a known path and add `@/path/to/dev-standards/skills/sql-standards/SKILL.md`.
- **Link in docs:** link to the file on GitHub from a README or pull request template.
- **Git submodule:** add it as a submodule when a repo needs the rules pinned to a version.

## Adding a standard

Add a folder under `skills/` with a `SKILL.md` that has `name` and `description` frontmatter, then bump `version` in `.claude-plugin/plugin.json`. Keep the Codex manifest aligned with the skills directory. Keep rules general and give the reason with each one.




