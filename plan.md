# Project Plan v0.2

## 1. 这份文件的作用

`plan.md` 是这个项目的总控文件，不负责承载产品细节，只负责管理推进顺序和状态。

它回答四个问题：

1. 我们当前处在哪个阶段
2. 接下来要做什么
3. 哪些文件是核心文档
4. 哪些文件是支持核心文档的支撑文件

当前原则：

**先把整体计划梳理清楚，再持续推进主 PRD、case、评测和 Harness。**

---

## 2. 当前进度

### 已完成

- 项目目录初始化
- Git 仓库初始化
- 主场景收敛为 `出库阻塞诊断与处置建议`
- 主 PRD 框架建立
- 计划文档建立
- 种子 case 第一版建立
- case / bad case / 测试集策略初稿
- 人机交互与 Agent 协作方式初稿
- HTML 阅读版生成并可浏览器打开
- 主 PRD 第 4.1 节 `产品背景与项目目标` 初稿完成
- 主 PRD 第 4.2 - 4.14 节正式正文完成
- 主 PRD 补充 mock service 版系统层反查说明
- 文档总索引 `index.md` 创建
- `index.md` 升级为带更新时间和变更摘要的目录面板
- `eval/rubric_v0.1.md` 创建
- `cases/output_templates_v0.1.md` 创建
- `cases/output_templates_v0.1.md` 调整为用户层 / 系统层双层结构
- `architecture/harness_design_v0.1.md` 创建
- `architecture/harness_design_v0.1.md` 细化为记忆 / 上下文 / 知识库 / 权限 / trace / 版本治理结构
- `architecture/harness_schemas_v0.1.md` 创建
- `architecture/harness_schemas_v0.1.md` 创建

### 进行中

- 核心文档与支持文档关系固化
- 反馈闭环设计补充
- mock service / simulation layer 设计补充
- 输出模板用户侧信息压缩优化
- Harness schema 实例化准备

### 待完成

- CLI runner 输入输出设计
- 迭代节奏与版本记录机制
---

## 3. 项目总阶段

建议项目按 6 个阶段推进。

### Phase 0：项目基线建立

目标：

- 统一目录
- 建立 Git
- 收敛主场景
- 形成总计划

产出：

- `plan.md`
- 主 PRD 框架
- 初步 case 文档

状态：

- 已完成

### Phase 1：产品定义与主 PRD

目标：

- 把产品写成统一主文档
- 明确边界、角色、流程、交互、MVP

产出：

- `docs/prd_master_v0.1.md`

状态：

- 已完成第一轮正文，进入审核与支撑文档准备

### Phase 2：场景资产化

目标：

- 把主场景拆成完整 case 资产
- 形成 bad case、回归 case、种子测试集

产出：

- `cases/seed_cases_v0.1.md`
- 后续扩展的 case 库

状态：

- 进行中

### Phase 3：交互与输出结构定稿

目标：

- 确定用户交互形态
- 确定输出卡片模板
- 明确不同角色看到的内容差异

产出：

- 交互稿
- 输出模板

状态：

- 进行中：输出模板已建立，后续继续细化角色化展示

### Phase 4：评测与 Harness 设计

目标：

- 把 case 变成可跑的评测资产
- 确定回归机制

产出：

- rubric v1
- Harness 设计稿
- Harness schemas
- 测试集分层方案

状态：

- 进行中：rubric、output template、harness 设计初稿已建立，准备进入 schema 细化

### Phase 5：MVP 设计与实现准备

目标：

- 把前面的产品定义、case、评测、交互收敛成 MVP 范围

产出：

- MVP 范围说明
- 实现优先级
- 技术准备清单

状态：

- 待开始正式展开

---

## 4. 当前推进顺序

后续严格按这个顺序推进：

1. 细化 Harness 输入输出规范
2. 定义 structured case / mock / trace / report schema
3. 准备 CLI runner 输入输出设计
4. 扩写 case 资产与回归集
5. 收敛 MVP

也就是说：

**不是先把 PRD 一口气写完，而是先定路线，再写 PRD，再让 case / 评测 / 交互围绕 PRD 长出来。**

---

## 5. 核心文档与支撑文档

### 5.1 核心文档

核心文档是直接定义项目方向和后续工作基线的文件。

#### 1. `plan.md`

作用：

- 管总计划
- 定阶段顺序
- 规定核心文档和支撑文档关系

地位：

- 项目推进总入口

#### 2. `docs/prd_master_v0.1.md`

作用：

- 项目的唯一主产品基线
- 后续 PRD 正文的正式承载位置

地位：

- 产品定义主文档

#### 3. `cases/seed_cases_v0.1.md`

作用：

- 当前主场景下的核心案例资产起点

地位：

- 产品训练资产核心入口

### 5.2 支撑文档

支撑文档是为核心文档提供分析、细化和方法支持的文件。

#### 1. `docs/product_prd_v0.1.md`

作用：

- 前期产品探索稿
- 后续内容逐步吸收到主 PRD

#### 2. `eval/case_strategy_v0.1.md`

作用：

- 解释 case、bad case、测试集怎么构建

#### 3. `architecture/interaction_and_protocol_v0.1.md`

作用：

- 解释人机交互方式
- 解释 Agent 内部协作方式

### 5.3 后续新增的支撑文档

#### 1. `eval/rubric_v0.1.md`

作用：

- 评分标准
- case 如何评测

#### 2. `architecture/harness_design_v0.1.md`

作用：

- Harness 结构
- 回放与回归策略

#### 3. `cases/output_templates_v0.1.md`

作用：

- 不同 case 的目标输出卡片模板

#### 4. `architecture/harness_schemas_v0.1.md`

作用：

- 固定 Harness 的 case / mock / trace / report schema

---

## 6. 文档关系

建议后续按下面逻辑理解整个项目：

- `plan.md`
  -> 决定项目怎么推进

- `docs/prd_master_v0.1.md`
  -> 定义产品是什么

- `cases/seed_cases_v0.1.md`
  -> 定义产品面对哪些真实问题

- `eval/case_strategy_v0.1.md`
  -> 定义这些问题怎么沉淀成测试资产

- `architecture/interaction_and_protocol_v0.1.md`
  -> 定义系统和用户、Agent 和 Agent 怎么互动

后续新增的：

- `eval/rubric_v0.1.md`
  -> 定义怎么评分

- `architecture/harness_design_v0.1.md`
  -> 定义怎么回放、回归、验证

- `architecture/harness_schemas_v0.1.md`
  -> 定义 Harness 输入输出结构

---

## 7. PRD 之后要做什么

主 PRD 不是终点。

主 PRD 完成第一轮之后，建议紧接着做以下事情：

1. 完整扩写主场景 case
2. 给 case 配输出模板
3. 写评分 rubric
4. 设计 Harness
5. 收敛 MVP 范围与优先级

也就是说，PRD 后面的工作主线应该是：

**PRD -> case -> 输出模板 -> 评分 -> Harness -> MVP**

不是写完 PRD 就直接开始做代码。

---

## 8. 更新规则

以后任何阶段性进展完成后，都要先更新 `plan.md` 再推进下一步。

建议每次更新至少同步三件事：

1. 当前已完成项
2. 当前进行中项
3. 下一步待办项

如果出现新的里程碑，也要同步补到对应阶段里。

---

## 9. 下一步动作

下一步建议：

1. 继续细化 Harness 的输入输出规范
2. 定义 structured case schema
3. 定义 mock service schema
4. 再进入 CLI runner 的设计
