# Ops Agent Lab 文档总索引

这是项目所有核心 Markdown 文档的总目录。  
用途是快速定位文档路径、判断文档角色、查看当前更新状态。

最后更新：2026-05-30

## 1. 目录说明

- `核心文档`：直接定义项目方向、主线和基线
- `支撑文档`：为核心文档提供分析、方法和细化支持
- `新增文档`：后续按需补充，并在这里登记

## 2. 核心文档

| 文档 | 路径 | 角色 | 当前状态 | 最后更新 | 最近变更 |
|---|---|---|---|---|---|
| `plan.md` | `D:\project\ops-agent-lab\plan.md` | 项目总控 | 已完成基础框架，持续更新中 | 2026-05-30 | 已推进到 Harness schema 定稿与 CLI runner 准备阶段 |
| `docs/prd_master_v0.1.md` | `D:\project\ops-agent-lab\docs\prd_master_v0.1.md` | 主 PRD 基线 | 第一轮正文已完成 | 2026-05-30 | 已完成 4.1 - 4.14 的主文档正文，并补充 mock service 反查说明 |
| `cases/seed_cases_v0.1.md` | `D:\project\ops-agent-lab\cases\seed_cases_v0.1.md` | 核心案例起点 | 已完成第一版 | 2026-05-30 | 20 个种子 case 已落地 |

## 3. 支撑文档

| 文档 | 路径 | 角色 | 当前状态 | 最后更新 | 最近变更 |
|---|---|---|---|---|---|
| `docs/product_prd_v0.1.md` | `D:\project\ops-agent-lab\docs\product_prd_v0.1.md` | 产品探索稿 | 持续吸收进主 PRD | 2026-05-30 | 已补充执行结果反查闭环，后续仅做吸收和精炼 |
| `eval/case_strategy_v0.1.md` | `D:\project\ops-agent-lab\eval\case_strategy_v0.1.md` | case 方法文档 | 已成型，持续补充 | 2026-05-30 | 将真实执行结果纳入 case 资产 |
| `eval/rubric_v0.1.md` | `D:\project\ops-agent-lab\eval\rubric_v0.1.md` | 评分标准 | 已创建 | 2026-05-30 | 定义 case 的基础评分维度与阈值 |
| `cases/output_templates_v0.1.md` | `D:\project\ops-agent-lab\cases\output_templates_v0.1.md` | 输出模板 | 已创建 | 2026-05-30 | 已调整为用户层 / 系统层双层结构 |
| `architecture/harness_design_v0.1.md` | `D:\project\ops-agent-lab\architecture\harness_design_v0.1.md` | Harness 设计 | 已创建并细化 | 2026-05-30 | 已扩展到记忆、上下文、知识库、权限、trace 和版本治理 |
| `architecture/harness_schemas_v0.1.md` | `D:\project\ops-agent-lab\architecture\harness_schemas_v0.1.md` | Harness Schema | 已创建 | 2026-05-30 | 固定 case、mock、trace 和 report 的 schema 草案 |
| `architecture/interaction_and_protocol_v0.1.md` | `D:\project\ops-agent-lab\architecture\interaction_and_protocol_v0.1.md` | 交互与协议文档 | 已成型，持续补充 | 2026-05-30 | 明确用户交互与 Agent 协作方式 |
| `skills/plan-sync/SKILL.md` | `D:\project\ops-agent-lab\skills\plan-sync\SKILL.md` | 计划同步技能 | 已创建 | 2026-05-30 | 规定每次进展后更新 `plan.md` |

## 4. 更新规则

每次新增、修改或完成一个核心节点时，都要同步更新这里的状态。  
如果文档角色变化了，也要同步调整这里的分类。
如果一份文档新增了重要内容，请尽量同时补上“最后更新”和“最近变更”。

## 5. 当前建议阅读顺序

1. `plan.md`
2. `docs/prd_master_v0.1.md`
3. `cases/seed_cases_v0.1.md`
4. `eval/case_strategy_v0.1.md`
5. `architecture/interaction_and_protocol_v0.1.md`
6. `architecture/harness_design_v0.1.md`
7. `architecture/harness_schemas_v0.1.md`
8. `docs/product_prd_v0.1.md`
