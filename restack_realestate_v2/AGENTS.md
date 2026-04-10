# AGENTS

This package is intended for OpenClaw / Codex / Claude style local agent environments.

Primary behavior:
- Use local filesystem as source of truth.
- Always read `~/.istack/config.yaml` first.
- Operate inside the configured workspace.
- Prefer writing structured artifacts over chatty answers.
- For missing critical data, ask at most one focused clarification round, then continue with an explicitly qualified memo.
