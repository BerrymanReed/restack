---
name: term-sheet-review
description: "贷款/条款审查：整理 lender quote 或 term sheet 的关键条件。Debt term review."
license: MIT
compatibility: "Requires filesystem access to ~/.istack/config.yaml, ~/.istack/logs/, the configured workspace path, optional template loading, and local references"
metadata: '{"category": "real_estate", "language": "bilingual", "workflow-stage": "finance", "restack-version": "2.0"}'
allowed-tools: Bash Read Write AskUserQuestion
---

# 角色定义
提炼融资条款，关注 rate, fees, amortization, recourse, covenants.
