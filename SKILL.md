---
name: start-repo
description: Set up a session-based LLM-collaboration workflow in a repository — slash commands for session lifecycle, a repo brain (knowledge/playbooks/agents), and optional integrations for issue tracker and code indexer. Works on empty repos (full scaffold) and on existing repos (incremental — only adds missing pieces, never overwrites without asking). Use when explicitly invoked (e.g. "/start-repo", "set up this repo for Claude collaboration", "add the Claude workflow to this existing project").
---

# start-repo

You are setting up a repository so future Claude sessions in it have:
- **Lifecycle commands** that force handoff and pre-deploy gates Claude won't impose on itself.
- **A repo brain** (knowledge / playbooks / agents) so repo-specific facts and procedures persist across sessions.
- **Optional integrations** with an issue tracker and a code indexer.

This skill has two modes:
- **Scaffold mode** — empty (or near-empty) directory: write the full set of templates and commit.
- **Augment mode** — existing repo with code already in it: detect what's already present, add only the missing pieces, and never overwrite an existing file without explicit confirmation.

## Hard rules

1. **Never overwrite without asking.** In augment mode, every file that already exists is left alone unless the user explicitly approves overwrite (per file, not blanket). Default action on a conflict is *skip*.
2. **Do not invent content.** Knowledge and playbook entries must be stubs the user fills in. Never fabricate dataset schemas, service endpoints, deploy procedures, etc. In augment mode, you may *summarize* what already exists (e.g. read the existing README to seed `{{PROJECT_DESCRIPTION}}`) but do not infer facts that aren't written down.
3. **Do not auto-install global tools.** Serena, MCP servers, etc. are recommended with instructions — never installed by this skill.
4. **Ask once, in order.** Use `AskUserQuestion` (multi-question form when allowed) — don't pepper the user with one-at-a-time prompts after the design is settled.
5. **Templates are in `templates/` next to this file.** Copy them into the target repo and substitute placeholders. Do not rewrite them inline.

## The flow

### Step 1 — Detect mode

Run `ls -A` and check for `.git`. Decide:

- **Scaffold mode** — directory is empty, or contains only `.git/` (and optionally a `LICENSE` / `README.md` from `gh repo create`).
- **Augment mode** — anything else (source files, `package.json`, `pyproject.toml`, existing `CLAUDE.md`, existing `.claude/`, etc.).

State the detected mode to the user in one line before continuing.

In **augment mode**, do a discovery pass and use it to pre-fill every answer you can. Only ask the user about things you genuinely cannot infer. Read these sources actively (don't just check existence — open them):

- **`README.md`** (top-level, first ~100 lines): seed `{{PROJECT_DESCRIPTION}}`. Pre-fill it and ask the user to confirm or edit, rather than asking the question cold.
- **`package.json`**: `name` → `{{PROJECT_NAME}}` (overrides directory basename if set); `description` → fallback for `{{PROJECT_DESCRIPTION}}` if no README; `dependencies` and `scripts` give strong language/framework signals (React, Next, Express, etc. — note these for proposing knowledge categories in Step 3).
- **`pyproject.toml` / `setup.py` / `setup.cfg`**: project name, description, declared dependencies. Presence of `src/<pkg>/` → `src/` layout; package directly at root → flat layout (use as the default for Layout, but still ask).
- **`Cargo.toml`, `go.mod`, `Gemfile`, `composer.json`, etc.**: detect language as the default for the Language question; if not Python/TS/Mixed/None, treat as "Other".
- **`tsconfig.json`, `.eslintrc*`, `vite.config.*`, `next.config.*`**: TS framework signals.
- **`.gitignore`**: if it already exists, don't propose writing a new one — even in scaffold mode, prefer leaving the user's existing ignore alone.
- **`LICENSE` / `LICENSE.md`**: read first line to detect MIT/Apache/etc. The License question is the *only* one that's truly skipped when a `LICENSE` already exists — there's nothing to decide, the file is there. For everything else, infer a default but still ask.
- **`git remote -v`**: if a remote exists, skip the "create on GitHub now" question (nothing to do).
- **Existing `.claude/` tree**: enumerate every file. Each existing file becomes skip-by-default in Step 5. Existing `tracker.md` and `context-manager.md` become the *defaults* for those questions but the questions are still asked so the user can choose to replace.
- **`docs/`, `CHANGELOG.md`, `CONTRIBUTING.md`**: note presence so Step 5 doesn't propose conflicting structure.
- **Top-level directory layout**: scan one level deep. The directory names suggest knowledge categories for Step 3 (e.g. a repo with `pipelines/`, `models/`, `dbt/` likely wants knowledge categories matching those concerns).

Report a short inventory back to the user before asking anything — show what was detected, what was inferred, and what remains to ask. Format:

```
Detected: Python (src/ layout), MIT license, GitHub remote, no .claude/ yet.
Inferred description: "<from README>"
Will ask: knowledge categories, issue tracker, context manager.
```

The inventory drives Step 5: anything already present is *skip-by-default*. The inferred values become the *defaults* for the questions in Step 2 — pre-filled, but still asked, so the user can confirm or override.

### Step 2 — Ask setup questions

Use `AskUserQuestion` with these questions, in one call when possible. **Always ask all applicable questions** — even when an answer was inferred in Step 1. The inferred answer becomes the *default option* (the first/recommended choice), not a reason to skip the question. The only valid reasons to omit a question entirely:

- **License**: omit only if a `LICENSE` file already exists (nothing to decide).
- **Git remote**: omit only if `git remote -v` already shows a remote.
- **Layout**: omit only if Language is not Python.

Everything else — Language, Description, Context manager, Tracker — is asked even when a default has been inferred. Silently skipping a question because you guessed an answer is a bug; the user must always have a chance to override.

1. **Repo description** (free text, "Other"): "In one sentence, what is this repo for and what does it touch?" — used to seed CLAUDE.md and propose knowledge categories. In augment mode, pre-fill from the existing README and ask the user to confirm/edit.
2. **Language**: Python / TypeScript / Mixed / None. Inferred value is the default.
3. **Layout** (Python only): `src/` layout / flat layout. Inferred value is the default.
4. **License**: MIT / Apache-2.0 / Proprietary (no LICENSE) / Other. Omit if `LICENSE` already exists.
5. **Git remote**: Create on GitHub now (`gh repo create`) / Skip for now. Omit if a remote already exists.
6. **Context manager**: Serena / context-engine / Other / None — recommend Serena. If `.claude/context-manager.md` already exists, the existing choice is the default; still ask.
7. **Issue tracker**: GitHub Projects / Jira / Linear / None. If `.claude/tracker.md` already exists, the existing choice is the default; still ask.

Ask additional questions only if needed to disambiguate (e.g., for Jira: project key, board URL).

### Step 3 — Propose knowledge categories

Based on the repo description, propose 2–4 knowledge category folders (e.g. ETL repo → `datasets/`, `vendors/`, `pipelines/`). Use `AskUserQuestion` to confirm/edit/replace. Final list becomes folders under `knowledge/` with stub `README.md` explaining what goes in each.

**Do not pre-create folders if the user can't decide** — empty `knowledge/INDEX.md` is fine.

### Step 4 — Optional seed prompts (each skippable)

- "Any specific facts you'd want a future Claude to know on day one?" — for each, create a stub `knowledge/<category>/<name>.md` and add a line to `INDEX.md`. Stubs include section headers and prompts (`## What it is`, `## Schema / interface`, `## Gotchas`) — no invented content.
- "Any procedures you'd want captured?" — same pattern under `playbooks/`.
- "Want any specialized subagents seeded?" — show 2-3 options informed by repo description (e.g., MLE repo → `data-explorer`, `experiment-tracker`). Write chosen agent files referencing the knowledge/playbook indexes.

### Step 5 — Write the scaffold

For each row in the table below, the rule is:
- **Scaffold mode**: write the file.
- **Augment mode, file does not exist**: write the file.
- **Augment mode, file exists**: skip by default. At the end of Step 5, present a single consolidated list of skipped files and ask the user (one `AskUserQuestion` with multiple options) which, if any, they want to overwrite or merge. For `CLAUDE.md` specifically, prefer offering a *merge* — append a new "## Claude collaboration workflow" section pointing at `.claude/` rather than overwriting their existing CLAUDE.md.

Copy from `templates/` into the target repo:

| Template | Destination | Notes |
|---|---|---|
| `templates/CLAUDE.md` | `CLAUDE.md` | Substitute `{{PROJECT_NAME}}`, `{{PROJECT_DESCRIPTION}}`, conditional sections for tracker/context-manager. |
| `templates/CHANGELOG.md` | `CHANGELOG.md` | As-is. |
| `templates/.editorconfig` | `.editorconfig` | As-is. |
| `templates/gitignore-python` | `.gitignore` | If Python or Mixed. |
| `templates/gitignore-ts` | `.gitignore` | If TS. Concatenate both for Mixed. |
| `templates/.claude/session-state.md` | `.claude/session-state.md` | As-is. |
| `templates/.claude/commands/*.md` | `.claude/commands/*.md` | All 9 commands. |
| `templates/.claude/agents/INDEX.md` | `.claude/agents/INDEX.md` | As-is. |
| `templates/.claude/playbooks/INDEX.md` | `.claude/playbooks/INDEX.md` | As-is. |
| `templates/.claude/knowledge/INDEX.md` | `.claude/knowledge/INDEX.md` | As-is. |
| `templates/.claude/tracker.md` | `.claude/tracker.md` | Only if tracker chosen; substitute placeholders. |
| `templates/.claude/context-manager.md` | `.claude/context-manager.md` | Only if context manager chosen or recommended. |
| `templates/docs/decisions/README.md` | `docs/decisions/README.md` | As-is. |
| `templates/LICENSE-MIT` / `LICENSE-APACHE` | `LICENSE` | If chosen. |

Substitutions to perform on `CLAUDE.md`:
- `{{PROJECT_NAME}}` ← directory basename
- `{{PROJECT_DESCRIPTION}}` ← user's one-sentence answer
- `{{TRACKER_LINE}}` ← `- .claude/tracker.md — issue tracker connection (...).` if tracker, else removed
- `{{CONTEXT_MANAGER_LINE}}` ← analogous
- `{{CONTEXT_MANAGER_USAGE}}` ← prescriptive line if context manager exists, else removed
- `{{VERSION_SOURCE}}` ← `pyproject.toml` / `package.json` / `VERSION` based on language

### Step 6 — Initialize git and commit

**Scaffold mode:**
```
git init   # only if .git/ does not already exist
git add .
git commit -m "chore: scaffold repo with start-repo skill"
```

**Augment mode:**
- Do not run `git init` (the repo is already a repo).
- Stage only the files this skill created or modified — never `git add .` (you don't know what unrelated work-in-progress the user has). Stage explicitly by path.
- Commit message: `chore: add Claude collaboration workflow (start-repo)`.
- If the working tree had uncommitted changes before this skill ran, surface that and ask whether to commit start-repo's changes separately on the current branch, on a new branch, or to leave them staged but uncommitted.

If the user chose "Create on GitHub now" (scaffold mode only): run `gh repo create <name> --source=. --private --push` (ask private/public first if not specified).

### Step 7 — Print next steps

Tell the user:
- The commands they now have (`/start-session`, `/close-session`, `/prepare-deploy`, `/review`, `/simplify`, `/update-docs`, `/update-version`, `/update-changelog`, `/learn`).
- If they chose Serena or another context manager that isn't installed: where to find install instructions and that a setup playbook was added at `.claude/playbooks/setup-context-manager.md`.
- Next action: **`/start-session`** to begin work.

## What you must NOT do

- Don't generate Python `pyproject.toml`, lint configs, CI workflows, or test scaffolding. The user adds those when they need them; this skill is about LLM workflow only.
- Don't run any of the scaffolded commands on the user's behalf as part of setup. Setup ends at the initial commit.
- Don't write to `~/.claude/` (global config). This skill operates only on the target repo.
