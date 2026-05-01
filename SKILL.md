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
6. **Steps 3 (knowledge categories) and 4 (seed prompts) are required.** Even if Step 1 inferred everything and Step 2 had nothing left to ask, you must still run Steps 3 and 4. The repo brain is the whole point of this skill — skipping straight from inventory to scaffold-write defeats it.

## The flow

### Step 1 — Detect mode

Run `ls -A` and check for `.git`. Decide:

- **Scaffold mode** — directory is empty, or contains only `.git/` (and optionally a `LICENSE` / `README.md` from `gh repo create`).
- **Augment mode** — anything else (source files, `package.json`, `pyproject.toml`, existing `CLAUDE.md`, existing `.claude/`, etc.).

State the detected mode to the user in one line before continuing.

In **augment mode**, do a discovery pass and use it to pre-fill every answer you can. Only ask the user about things you genuinely cannot infer. Read these sources actively (don't just check existence — open them):

- **`README.md`** (top-level, first ~100 lines): seed `{{PROJECT_DESCRIPTION}}`. Pre-fill it and ask the user to confirm or edit, rather than asking the question cold.
- **`package.json`**: `name` → `{{PROJECT_NAME}}` (overrides directory basename if set); `description` → fallback for `{{PROJECT_DESCRIPTION}}` if no README; `dependencies` and `scripts` give strong language/framework signals (React, Next, Express, etc. — note these for proposing knowledge categories in Step 3).
- **`pyproject.toml` / `setup.py` / `setup.cfg`**: project name, description, declared dependencies. Presence of `src/<pkg>/` → `src/` layout; package directly at root → flat layout. Don't ask Layout.
- **`Cargo.toml`, `go.mod`, `Gemfile`, `composer.json`, etc.**: detect language; if not Python/TS/Mixed/None, treat as "Other" and skip Python-specific questions.
- **`tsconfig.json`, `.eslintrc*`, `vite.config.*`, `next.config.*`**: TS framework signals.
- **`.gitignore`**: if it already exists, don't propose writing a new one — even in scaffold mode, prefer leaving the user's existing ignore alone.
- **`LICENSE` / `LICENSE.md`**: read first line to detect MIT/Apache/etc. and skip the License question.
- **`git remote -v`**: skip the "create on GitHub now" question if a remote already exists.
- **Existing `.claude/` tree**: enumerate every file. Each existing file becomes skip-by-default in Step 5. Existing `tracker.md` → skip the tracker question. Existing `context-manager.md` → skip that question.
- **`docs/`, `CHANGELOG.md`, `CONTRIBUTING.md`**: note presence so Step 5 doesn't propose conflicting structure.
- **Top-level directory layout**: scan one level deep. The directory names suggest knowledge categories for Step 3 (e.g. a repo with `pipelines/`, `models/`, `dbt/` likely wants knowledge categories matching those concerns).

Report a short inventory back to the user before asking anything — show what was detected, what was inferred, and what remains to ask. Format:

```
Detected: Python (src/ layout), MIT license, GitHub remote, no .claude/ yet.
Inferred description: "<from README>"
Will ask: knowledge categories, issue tracker, context manager.
```

The inventory drives Step 5: anything already present is *skip-by-default*. The inferred values become the *defaults* for the questions in Step 2 — pre-filled, not re-asked.

### Step 2 — Ask setup questions

Use `AskUserQuestion` with these questions, in one call when possible. **Skip questions whose answer was inferred in Step 1** (e.g. don't ask Language if `pyproject.toml` already exists; don't ask License if `LICENSE` already exists). Confirm inferred values inline in the next assistant message rather than re-asking.

**How to phrase each question (REQUIRED).** The user is often setting up their first repo of this kind and doesn't know what each option implies. Every question below must:
1. State the **recommended default** in the question prompt (e.g. "Recommended: `src/` layout").
2. In each option's `description` field, give a one-line **tradeoff** — what you gain and what you give up if you pick it. Not just a definition.
3. Mark the recommended option with a leading "✅ Recommended — " in its description so it stands out.

Do NOT just list options without context. The point is to open the box AND explain what's inside it.

Questions:

1. **Repo description** (free text, "Other"): "In one sentence, what is this repo for and what does it touch?" — used to seed CLAUDE.md and propose knowledge categories. In augment mode, pre-fill from the existing README and ask the user to confirm/edit. (No tradeoff framing needed — it's free text.)
2. **Language**: Python / TypeScript / Mixed / None. Skip if inferred. (Factual — no recommendation, but note in descriptions which `.gitignore` template each pulls in.)
3. **Layout** (Python only): `src/` layout / flat layout. Skip if inferred.
   - Recommend `src/`. Tradeoffs to surface: `src/` prevents accidental imports of the in-tree package before install (catches packaging bugs early, plays nicer with editable installs and tests); flat is simpler and fine for scripts/notebooks repos but bites you the moment you publish.
4. **License**: MIT / Apache-2.0 / Proprietary (no LICENSE) / Other. Skip if `LICENSE` already exists.
   - Recommend MIT for most open-source. Tradeoffs: MIT is shortest and most permissive (max adoption, no patent grant); Apache-2.0 adds an explicit patent grant and contributor terms (better for corporate/contributor-heavy projects, slightly more friction); Proprietary = no LICENSE file means **all rights reserved by default** and nobody can legally use or contribute — only pick this if that's what you want.
5. **Git remote**: Create on GitHub now (`gh repo create`) / Skip for now. Skip if `git remote -v` already shows a remote.
   - Tradeoffs: creating now means the first commit is pushed immediately and history starts public/private as chosen; skipping lets you set things up locally first and wire up the remote later.
6. **Context manager**: Serena / context-engine / Other / None.
   - Recommend Serena. Tradeoffs: Serena indexes symbols and gives Claude fast precise lookups (best for medium-to-large codebases — saves a lot of token spend on grep/read); context-engine is lighter and works without an external server; None means Claude reads files cold every session (fine for tiny repos, expensive for big ones).
7. **Issue tracker**: GitHub Projects / Jira / Linear / None.
   - Tradeoffs: GitHub Projects keeps issues next to the code (zero extra setup, weakest cross-team rollups); Jira is heavyweight but standard at companies (rich workflows, slow UX); Linear is fast and developer-friendly (paid, smaller ecosystem); None means session work isn't tied to tickets — fine for solo/learning repos, painful once you have collaborators.

Ask additional questions only if needed to disambiguate (e.g., for Jira: project key, board URL).

### Step 3 — Propose knowledge categories (REQUIRED — do not skip)

This step is the heart of the skill. Even if every Step 2 question was skipped (because everything was inferred), **you must still run Step 3**. Skipping it because "everything looked auto-detected" is a bug.

Based on the repo description (and the top-level directory scan from Step 1), propose 2–4 knowledge category folders (e.g. ETL repo → `datasets/`, `vendors/`, `pipelines/`; React app → `components/`, `state/`, `api/`). Use `AskUserQuestion` to confirm/edit/replace. Final list becomes folders under `knowledge/` with a stub `README.md` explaining what goes in each.

**Frame the question with guidance, not just a list.** Tell the user: good knowledge categories are *nouns the repo revolves around* — things you'd otherwise re-explain to a new collaborator every time (datasets, external services, domain models). Bad categories are generic engineering buckets (`utils`, `helpers`, `misc`) — those rot fast and end up holding everything. Aim for 2–4: too few collapses everything into one folder; too many splinters knowledge so nothing accumulates. In each option's description, briefly say *what would live there* so the user can judge fit.

If the user genuinely cannot decide, accept that and leave `knowledge/INDEX.md` empty — but the question must be asked first. "Empty by user choice" is a different outcome from "never asked."

### Step 4 — Seed prompts (REQUIRED — each individual seed is skippable, but the prompts must be presented)

This step is also mandatory regardless of what Step 1 inferred. The user can decline each individual seed, but you must offer all three:

- "Any specific facts you'd want a future Claude to know on day one?" — for each, create a stub `knowledge/<category>/<name>.md` and add a line to `INDEX.md`. Stubs include section headers and prompts (`## What it is`, `## Schema / interface`, `## Gotchas`) — no invented content. *Frame it for the user:* good knowledge entries are facts that aren't in the code (vendor quirks, dataset semantics, why a column is named oddly); bad entries restate what the code already says — those go stale and mislead.
- "Any procedures you'd want captured?" — same pattern under `playbooks/`. *Frame it:* good playbooks are multi-step procedures with gotchas (deploy, backfill, rotate-credentials); bad playbooks are single commands that belong in a Makefile or README.
- "Want any specialized subagents seeded?" — show 2-3 options informed by repo description (e.g., MLE repo → `data-explorer`, `experiment-tracker`). Write chosen agent files referencing the knowledge/playbook indexes. *Frame it:* subagents pay off when a task recurs with the same shape and benefits from isolated context (keeps the main session clean); for one-off work, the main session is fine — don't seed agents speculatively.

Present the three prompts as one `AskUserQuestion` call when possible (per Hard rule #4). User answering "no/skip" to any one is fine; not asking at all is not.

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
