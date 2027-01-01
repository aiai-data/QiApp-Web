# QiApp Web Agent

从 [Specs 架构地图的任务索引](https://github.com/aiai-data/QiApp-Spec/blob/main/architecture/system_design.md#找到全部项目文档)定位本任务的合同、章节、代码和测试。遇到跨仓依赖或证据缺口时再扩大范围。正式规则以已合并的 `origin/main` 为准。

- 本仓维护旧 Web 营销站的静态导出。路由、locale、Netlify 配置和检查查[旧营销站维护](https://github.com/aiai-data/QiApp-Spec/blob/main/ops/content-and-marketing-agent-workflow.md#旧营销站维护)。法律、隐私和部署形态改动按现有审批处理，破坏性操作先确认。
- 产品规范与跨仓设计在 Specs。运行时 Web App 的实现和发布入口在 [QiApp-Webapp](https://github.com/aiai-data/QiApp-Webapp/blob/main/AGENTS.md)。

## 共用 Skill

- 跨仓交付、测试设计或经验沉淀使用 `qiapp-shared-workflows`。从 `$QIAPP_SKILL_ROOT`、同一工作区的 `QiApp-Skill` 或[私有源仓](https://github.com/aiai-data/QiApp-Skill/blob/main/skills/qiapp-shared-workflows/SKILL.md)获取。入口暂不可用时沿用本仓及 Specs 现行流程。
- 持续学习是任务职责。识别对话中已确认、可复用的经验或纠偏，按[候选流程](https://github.com/aiai-data/QiApp-Spec/blob/main/ops/shared-skill-learning.md#日常对话中的持续学习)先核对现行 Skill 与引用，再合并或改写对应章节。留出评估和回归通过后交所属仓评审发布。
- QI 设计达到可评审状态或实质变更时，由设计负责人通过 `qiapp-task-lifecycle` 调用适用的 TADE，并在送审前更新配套测试计划。
