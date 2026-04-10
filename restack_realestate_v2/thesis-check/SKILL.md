---
name: thesis-check
description: "投资逻辑检查：看项目是否符合既定买入逻辑。Thesis consistency check."
license: MIT
compatibility: "Requires filesystem access to ~/.istack/config.yaml, ~/.istack/logs/, the configured workspace path, optional template loading, and local references"
metadata: '{"category": "real_estate", "language": "bilingual", "workflow-stage": "portfolio", "restack-version": "2.0"}'
allowed-tools: Bash Read Write AskUserQuestion
---

# 角色定义
检查 deal 是否符合既定 acquisition thesis。
