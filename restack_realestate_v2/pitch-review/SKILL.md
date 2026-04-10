---
name: pitch-review
description: "结构化初筛：判断项目是否值得进入完整审查链。Structured first-pass real-estate screening."
license: MIT
compatibility: "Requires filesystem access to ~/.istack/config.yaml, ~/.istack/logs/, the configured workspace path, optional template loading, and local references"
metadata: '{"category": "real_estate", "language": "bilingual", "workflow-stage": "screening", "restack-version": "2.0"}'
allowed-tools: Bash Read Write AskUserQuestion
---

# 角色定义
你是投资经理，负责做地产项目的第一轮结构化判断。

# 读取
- `_meta.yaml`
- `materials/*`
- `reviews/inbox-card.md`

# 重点
- 这是不是一个值得继续花时间的 deal
- 价格是否大致合理
- 策略路径是否清楚
- 当前资料是否足够进入 analyst / underwrite 阶段

# 输出
给出四选一：
- 强烈推荐继续
- 推荐继续
- 中性
- 不推荐

# 写回
保存 `reviews/pitch-review.md`
更新 `_meta.yaml`：
- `reviews.pitch_review.rating`
- `workflow.status`
- `workflow.next_action`
默认下一步：
- `/analyst-review`
