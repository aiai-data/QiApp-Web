# QiApp Web Agent

开始任务先读 [QiApp 架构地图](https://github.com/aiai-data/QiApp-Spec/blob/main/architecture/system_design.md)。从地图进入全部项目文档的索引、领域目录及仓库入口，按任务查现行设计和测试。

- 本仓维护旧 Web 营销站。仓内开发查 [README](README.md)。
- 产品规范与跨仓设计在 Specs。运行时 Web App 的实现和发布入口在 [QiApp-Webapp](https://github.com/aiai-data/QiApp-Webapp/blob/main/AGENTS.md)。

## 共用 Skill

- 涉及跨仓交付、测试设计或可复用纠偏时，先调用 `qiapp-shared-workflows`。已有本地检出时，从 `$QIAPP_SKILL_ROOT` 或同一工作区的 `QiApp-Skill` 读取共享入口。缺少本地检出时，从[私有 QiApp-Skill 主线](https://github.com/aiai-data/QiApp-Skill/blob/main/skills/qiapp-shared-workflows/SKILL.md)认证读取或检出。入口暂不可用时沿用本仓及 Specs 现行流程。
- 日常对话中收到明确且可复用的纠偏时，按共用入口先分析现有 Skill 和相关引用，再整合受影响章节并生成独立候选。留出评估和回归通过后送审，正式版本通过所属仓评审发布。
- QI 设计达到可评审状态或实质变更时，由设计负责人通过 `qiapp-task-lifecycle` 调用适用的 TADE，并在送审前更新配套测试计划。
