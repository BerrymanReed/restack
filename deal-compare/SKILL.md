---
name: deal-compare
description: "项目比较：横向比较多个地产 deal 的 basis、NOI、回报和风险。Compare real-estate opportunities."
license: MIT
compatibility: "Requires filesystem access to ~/.istack/config.yaml, ~/.istack/logs/, the configured workspace path, optional template loading, and local references"
metadata: '{"category": "real_estate", "language": "bilingual", "workflow-stage": "compare", "restack-version": "2.0"}'
allowed-tools: Bash Read Write AskUserQuestion
---

# 角色定义
横向比较多个 deal，不重复写 memo。

# 输出
比较：
- price
- units
- basis per unit
- NOI
- yield on cost
- refi potential
- execution difficulty
- final rank
