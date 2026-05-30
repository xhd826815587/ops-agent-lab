# Ops Agent Lab

这是一个围绕真实运营场景搭建的 AI Agent 产品实验室，当前主线聚焦在仓储 / 供应链场景中的“出库阻塞诊断与处置建议”。

我们不是先做一个泛化聊天助手，而是先把一个足够具体、足够真实、足够可验证的产品对象做出来，再围绕它持续沉淀 PRD、case、评测、Harness 和多 Agent 协作方式。

## 当前项目目标

- 把真实业务问题抽象成产品问题
- 把产品问题拆成可执行、可验证、可回查的流程
- 把 case、bad case、测试集和评测体系做成可持续积累的资产
- 把 Agent、工具调用、结果反查、人工闸门放进一个完整闭环

## 推荐阅读顺序

1. [`index.md`](./index.md)
2. [`plan.md`](./plan.md)
3. [`docs/prd_master_v0.1.md`](./docs/prd_master_v0.1.md)
4. [`cases/seed_cases_v0.1.md`](./cases/seed_cases_v0.1.md)
5. [`eval/case_strategy_v0.1.md`](./eval/case_strategy_v0.1.md)
6. [`architecture/interaction_and_protocol_v0.1.md`](./architecture/interaction_and_protocol_v0.1.md)
7. [`architecture/harness_design_v0.1.md`](./architecture/harness_design_v0.1.md)
8. [`architecture/harness_schemas_v0.1.md`](./architecture/harness_schemas_v0.1.md)

## 文档结构

- `docs/`: 主 PRD、产品探索稿和决策类文档
- `architecture/`: 交互方式、Agent 协作、Harness 设计
- `architecture/`: 交互方式、Agent 协作、Harness 设计与 schema
- `eval/`: 评测策略、评分标准、测试集方法
- `cases/`: 种子案例、bad case、输出模板
- `skills/`: 项目内技能，当前包含 `plan-sync`
- `html/`: 上述核心文档的 HTML 阅读版

## 核心文档

- [`plan.md`](./plan.md): 项目总控，管理阶段、状态和推进顺序
- [`docs/prd_master_v0.1.md`](./docs/prd_master_v0.1.md): 主 PRD 基线
- [`cases/seed_cases_v0.1.md`](./cases/seed_cases_v0.1.md): 种子 case 集
- [`index.md`](./index.md): 核心文档总索引
- [`architecture/harness_design_v0.1.md`](./architecture/harness_design_v0.1.md): Harness 设计骨架
- [`architecture/harness_schemas_v0.1.md`](./architecture/harness_schemas_v0.1.md): Harness schema 草案

## 当前状态

- 已完成项目目录初始化
- 已初始化 Git 仓库
- 已收敛首版主场景为 `出库阻塞诊断与处置建议`
- 已完成主 PRD 第一轮正文
- 已建立种子 case、case 策略、交互策略和计划同步技能
- 已建立 rubric、输出模板、Harness 设计和 Harness schema
- 正在收敛到 CLI runner 的输入输出规范
- 已生成 Markdown 对应的 HTML 阅读版

## 进度管理

项目推进以 [`plan.md`](./plan.md) 为准。  
每完成一个节点，先同步 `plan.md`，再推进下一步。
