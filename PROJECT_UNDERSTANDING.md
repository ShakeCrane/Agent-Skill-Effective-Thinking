# PROJECT_UNDERSTANDING.md · Cognitive Agent Skill

## 项目定位
实验性的 Agent 认知控制与评测框架，包含技能分派、策略与评测。

## 权威与入口
- 项目约束与背景：[AGENTS.md](AGENTS.md)、[SKILL-DISPATCH.md](SKILL-DISPATCH.md)、[SKILL.md](SKILL.md)、[docs/dsh-integration.md](docs/dsh-integration.md)。
- 按任务选读实现或证据：[router](router)、[strategies](strategies)、[evals](evals)、[scripts](scripts)、[package.json](package.json)。
- 小队约定：[TEAM.md](TEAM.md)。

## 验收边界
把框架规则、宿主同步与效果评测区分开。离线一致性检查和真实宿主、模型实验分别记证据；没有授权不启动额外模型预算或发布包。

## 已核实与待核
- 2026-11-27（北京时间）：已核对本工作区入口、上述文档/源码路径和 Git HEAD `f63b6206`。这是治理基线，不证明当前功能、部署或外部交付通过。
- 活动工单、真实环境版本和后续工作按需核对；未在此次文档整理中重新运行项目测试。
