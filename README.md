# restack-realestate

地产版 `istack`：把原始的多角色投资工作流，完整改造成适用于 **multifamily / ADU / value-add rental housing** 的本地优先 AI skill 框架。

## 定位
这不是通用聊天提示词集合，而是一套可安装到 OpenClaw 的本地技能包，目标是让你的 AI 代理像一个地产投资团队一样工作：

`/inbox -> /triage -> /pitch-review -> /analyst-review -> /property-underwrite -> /cfo-review -> /risk-review -> /cio-review -> /ic-decision`

## 适用对象
- 洛杉矶、南加州、多户住宅、小型 value-add 项目
- 已有租金现金流 + ADU/JADU 增值路线
- 需要把网页、broker 文案、rent roll、现场纪要、财务测算统一沉淀到本地项目库

## 本版核心改动
- 把原 `VC-first` 的对象模型替换为地产 deal 模型
- 把 `_meta.yaml` 升级成项目总索引 + 假设注册表 + workflow 状态单
- 新增 `analyst-review`：从分析师视角做宏观、人口、就业、周边设施、发展前景、微观位置分析
- 强化 `triage`：区分
  - 买入持有 / Buy-and-hold
  - ADU 加建 / ADU-addition
  - 混合改造 / Hybrid value-add
- 强化 `cfo-review`：重点审查
  - 总成本 / Total project cost
  - NOI / debt service / DSCR
  - NPV / perpetuity NPV
  - refinance proceeds / remaining equity
  - sensitivity analysis
- 内置模板和 demo 全部切到地产语境

## 目录
- `builtin-templates/`：默认输出模板
- `docs/`：数据结构、安装、Excel 映射说明
- `references/`：地产分析框架、估值方法、建模规则
- `examples/`：示例项目
- `*/SKILL.md`：各角色技能定义

## 安装到 OpenClaw
```bash
chmod +x setup uninstall check
./setup --agent openclaw --force-overwrite
```

安装后：
1. 关闭旧 session
2. 新开 OpenClaw 会话
3. 在浏览器里测试：
```text
/skill inbox
/skill analyst-review
/skill cfo-review
```

## 建议使用方式
- 浏览器里用 slash commands 触发 skills
- WhatsApp 里主要发送普通资料、补充说明、网页链接、语音转文字
- 不依赖 WhatsApp 的 `/...` 作为唯一入口

## 默认本地配置
- `~/.istack/config.yaml`
- `~/.istack/logs/activity.log`
- 默认 workspace：`~/restack_workspace`

## 免责声明
本项目是地产投资辅助工作流，不替代律师、税务师、建筑师、贷款经纪人、持牌地产经纪人或工程顾问的正式意见。
