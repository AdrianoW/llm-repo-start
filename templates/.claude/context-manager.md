# Context manager

Tool: <serena | context-engine | other>
Invocation: <MCP server name | CLI command | Skill name>

## Repo-specific config
- Languages indexed: <python, typescript, ...>
- Paths to index: <src/, lib/, ...>
- Excludes: <node_modules/, .venv/, build/, ...>

## How Claude should use it
Before reading files broadly, query the context manager for symbols, imports, and structure. Use the targeted output to decide which files to read in full. Avoid `grep -r` and full-tree `Read` when the indexer can answer directly.

## Setup status
<installed | needs-install — see playbooks/setup-context-manager.md>
