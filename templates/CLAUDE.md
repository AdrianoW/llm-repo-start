# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Working agreement with Claude

This repo uses a session-based workflow. Follow it.

### At the start of every session
Run `/start-session` **before** doing substantive work. It loads the handoff
from `.claude/session-state.md` and establishes the session intent. Do not
skip it — past-session context lives there, not in your memory.

### During the session
- Stay on the declared session intent. If the user asks for something
  off-intent, surface the drift before doing it.
- **Consult the repo brain before guessing.** Before doing anything involving
  a repo-specific fact or procedure, scan `.claude/knowledge/INDEX.md` and
  `.claude/playbooks/INDEX.md` and read any entry whose one-line description
  matches. The brain holds facts you cannot reconstruct from the code.
- **When you learn something reusable, run `/learn`.** A new gotcha, a
  non-obvious step, an environment quirk — these belong in the brain so the
  next session doesn't rediscover them.
- **Delegate to repo subagents when their specialty matches.** Check
  `.claude/agents/INDEX.md` — if a listed agent fits the task, dispatch it
  instead of doing the work yourself.
{{CONTEXT_MANAGER_USAGE}}
- Use `/review` and `/simplify` on changed files before declaring work done.
- Use `/update-docs` when you change a public API, CLI, or user-facing behavior.

### At the end of every session
Run `/close-session`. It writes the handoff to `.claude/session-state.md`
and (if WIP exists) commits to a `wip/<branch>` branch. Don't end a session
without it — the next session has no other way to know what you were doing.

### Before merging or releasing
Run `/prepare-deploy`. It is a gate, not a formality:
- Tests + lint + types pass
- Version bumped (`/update-version`) if user-visible changes
- CHANGELOG updated (`/update-changelog`)
- Docs current (`/update-docs`)

Do not merge or tag if `/prepare-deploy` reports failures the user hasn't
explicitly waived.

## Project state lives in
- `.claude/session-state.md` — in-flight work, handoff between sessions
- `.claude/knowledge/` — durable repo-scoped facts. Start at `INDEX.md`.
- `.claude/playbooks/` — repo-specific procedures. Start at `INDEX.md`.
- `.claude/agents/` — specialized subagents available in this repo. Start at `INDEX.md`.
{{TRACKER_LINE}}
{{CONTEXT_MANAGER_LINE}}
- `CHANGELOG.md` — release-facing changes (Keep-a-Changelog format)
- `docs/decisions/` — ADRs for non-obvious choices
- `{{VERSION_SOURCE}}` — single source of truth for version

## Conventions
<!-- Fill in: language, layout, test command, any project-specific rules. -->
