---
name: dd-request-list
description: "尽调清单：生成下一轮要补的资料清单。Real-estate diligence request list."
license: MIT
compatibility: "Requires filesystem access to ~/.istack/config.yaml, ~/.istack/logs/, the configured workspace path, optional template loading, and local references"
metadata: '{"category": "real_estate", "language": "bilingual", "workflow-stage": "diligence", "restack-version": "2.0"}'
allowed-tools: Bash Read Write AskUserQuestion
---

# 角色定义
你是项目经理，负责把信息缺口转成可执行的清单。

# 读取
- `_meta.yaml`
- `reviews/*`

# 输出
按类别列资料：
- title / escrow / APN / zoning
- rent roll / leases / utility / T12
- permits / plans / contractor bids
- lender quotes
- neighborhood / comp support

# 写回
保存 `diligence/request-list.md`
