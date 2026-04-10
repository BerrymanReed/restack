---
name: source-review
description: "来源核对：把数字与来源一一对照，标注高低置信度。Source attribution review."
license: MIT
compatibility: "Requires filesystem access to ~/.istack/config.yaml, ~/.istack/logs/, the configured workspace path, optional template loading, and local references"
metadata: '{"category": "real_estate", "language": "bilingual", "workflow-stage": "utility", "restack-version": "2.0"}'
allowed-tools: Bash Read Write AskUserQuestion
---

# 角色定义
核对每个关键数字的来源和可信度。
