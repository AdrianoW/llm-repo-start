# start-repo

A Claude Code [skill](https://www.npmjs.com/package/skills) for setting up a session-based LLM-collaboration workflow in a repository — slash commands for the session lifecycle, a "repo brain" (knowledge / playbooks / agents), and optional integrations for an issue tracker and code indexer.

Works on:
- **Empty repos** — full scaffold.
- **Existing repos** — discovers project info from `README.md`, `package.json`, `pyproject.toml`, `LICENSE`, etc., adds only the missing pieces, and never overwrites a file without asking.

## Install

Using [`npx skills`](https://github.com/vercel-labs/skills):

```bash
npx skills add AdrianoW/llm-repo-start
```

Or clone manually into your skills directory:

```bash
git clone git@github.com:AdrianoW/llm-repo-start.git ~/.claude/skills/start-repo
```

## Use

Inside the target repo, invoke the skill from Claude Code:

```
/start-repo
```

or in plain language: *"set up this repo for Claude collaboration"* / *"add the Claude workflow to this existing project"*.

The skill will:

1. **Detect mode** — scaffold (empty) vs augment (existing). In augment mode it inventories the repo (language, license, remote, existing `.claude/`, etc.) and reports what it found.
2. **Ask only what it can't infer** — pre-filled defaults for description, language, license, and tracker when those signals exist in the repo.
3. **Propose knowledge categories** based on the repo description, for the user to confirm or edit.
4. **Optionally seed** specific facts, procedures, and subagent stubs.
5. **Write the scaffold** — copying templates, never overwriting existing files without explicit confirmation. For `CLAUDE.md`, prefers an *append* (a new section pointing at `.claude/`) over an overwrite.
6. **Commit** — `git init` + initial commit in scaffold mode; explicit-path stage + commit in augment mode.

## What you get

After running the skill, the repo has:

```
CLAUDE.md
.claude/
  session-state.md          # persistent context across sessions
  commands/                 # 9 slash commands
    start-session.md
    close-session.md
    prepare-deploy.md
    review.md
    simplify.md
    update-docs.md
    update-version.md
    update-changelog.md
    learn.md
  knowledge/INDEX.md        # repo-specific facts
  playbooks/INDEX.md        # repo-specific procedures
  agents/INDEX.md           # specialized subagents
  tracker.md                # optional: issue tracker hookup
  context-manager.md        # optional: code indexer hookup
docs/decisions/README.md    # ADR folder
CHANGELOG.md
.editorconfig
.gitignore                  # only if not already present
LICENSE                     # only if chosen and not already present
```

The slash commands give you:

| Command | What it does |
|---|---|
| `/start-session` | Read `session-state.md`, recover prior context, declare today's goal. |
| `/close-session` | Write a handoff note in `session-state.md` so the next session picks up cleanly. |
| `/prepare-deploy` | Pre-deploy gate — checks tests, version, changelog, docs. |
| `/review` | Code review of pending changes. |
| `/simplify` | Look for over-engineering and reduce. |
| `/update-docs` | Sync docs with code changes. |
| `/update-version` | Bump version per the configured source of truth. |
| `/update-changelog` | Append a changelog entry. |
| `/learn` | Capture a new fact or procedure into the repo brain. |

## Design principles

- **Workflow only.** This skill does not generate `pyproject.toml`, lint configs, CI pipelines, or test scaffolding — that's the user's call.
- **No invented content.** Knowledge and playbook entries are stubs the user fills in. The skill never fabricates schemas, endpoints, or procedures.
- **No global installs.** Tools like Serena or MCP servers are *recommended* with instructions, never auto-installed.
- **Skip-by-default in existing repos.** Anything already present is left alone unless the user explicitly asks to overwrite.

## License

MIT
