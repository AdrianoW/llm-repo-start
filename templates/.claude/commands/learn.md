---
description: Capture a reusable insight into the repo brain (knowledge or playbook)
---

You just figured something out worth remembering. Capture it now or it's lost. Usage: `/learn` (you propose what's worth saving) or `/learn <topic>` (the user names it).

## Steps

### 1. Identify the insight
Look at the recent conversation. What was the non-obvious thing — a dataset quirk, a deploy gotcha, a service auth detail, a "this looked broken but actually..."? Propose it in one sentence: "I'd save: '<one-sentence insight>'. OK?"

If user redirects, follow their lead.

### 2. Decide knowledge vs playbook
- **Knowledge** = a *fact* (schema, ownership, threshold, gotcha, config value).
- **Playbook** = a *procedure* (how to do X end-to-end).

If unclear, ask once.

### 3. Pick a category
Read the relevant `INDEX.md` (`.claude/knowledge/INDEX.md` or `.claude/playbooks/INDEX.md`). Find the best-matching category. If nothing matches, propose a new category name and ask the user.

### 4. Write the entry
- Filename: short-kebab-case, e.g. `bcf-country-iso-mismatch.md`.
- For **knowledge**, structure:
  ```markdown
  # <Title>

  **Summary:** <one sentence — this becomes the INDEX line>
  **Last verified:** <YYYY-MM-DD>

  ## What it is
  ## Why it matters / when it bites
  ## How to verify / use
  ## Related
  ```
- For **playbook**, structure:
  ```markdown
  # <Title>

  **When to use:** <one sentence — this becomes the INDEX line>
  **Last verified:** <YYYY-MM-DD>

  ## Pre-conditions
  ## Steps
  1. ...
  ## Verification
  ## Rollback / failure modes
  ```

### 5. Update the INDEX
Append a line to the relevant `INDEX.md`:
```
- [<title>](<category>/<filename>) — <one-line summary>
```
Keep entries alphabetical within a category.

### 6. Commit (ask first)
Show the user the new file + INDEX diff. If they approve, commit:
```
git add .claude/<knowledge|playbooks>/...
git commit -m "learn: <title>"
```

## What NOT to do
- Do NOT save what's derivable from code. The brain is for what code can't tell you.
- Do NOT save session-specific state (use `/close-session` for that).
- Do NOT save secrets or credentials.
- Do NOT invent details — if you're not sure of a value, leave it as `<TBD>` for the user to fill.
