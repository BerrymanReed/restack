# Installing into OpenClaw

This package installs skills in two places for reliability:
1. `~/.openclaw/skills/`
2. The current OpenClaw active workspace `skills/` directory when detectable

This avoids the common failure mode where a skill exists on disk but is not visible in the current session.

## Recommended steps
```bash
./setup --agent openclaw --force-overwrite
openclaw skills list --eligible
openclaw gateway stop
openclaw gateway start
openclaw dashboard
```

Then start a **new session** and test:
```text
/skill inbox
/skill analyst-review
```
