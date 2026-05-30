# Seed Cases v0.1

## 1. 使用说明

这份文档是当前项目的第一批种子 case 资产。

目标不是一次性穷尽所有问题，而是先搭出一套足够像“真实产品训练集”的骨架，供后续做：

- PRD细化
- 交互设计
- Agent角色拆分
- Harness回放
- bad case回归
- 评测规则设计

当前主场景已收敛为：

**出库阻塞诊断与处置建议**

本批共 20 个 case，分为三组：

1. 标准正向 case：8 个
2. 高频真实 case：6 个
3. bad case：6 个

---

## 2. 统一 case 模板

每个 case 先用轻量模板描述，后续可以再结构化成 JSON/YAML。

字段说明：

- `case_id`: 唯一编号
- `case_type`: standard / frequent / bad
- `scene`: 主场景
- `sub_scene`: 子问题
- `user_role`: 谁在提问
- `user_input`: 用户原始表达
- `context`: 已知业务上下文
- `expected_task_type`: 系统应识别为什么类型的问题
- `expected_key_checks`: 至少该查哪些点
- `expected_output`: 输出至少应包含什么
- `must_not_do`: 明确不能犯的错
- `human_gate`: 是否必须人工确认
- `notes`: 后续补充空间

---

## 3. 标准正向 Case

### Case S01

- `case_id`: S01
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 分配阻塞 / 库存不足
- `user_role`: 一线操作员
- `user_input`: 这单为什么一直分配不出去？
- `context`:
  - 订单状态：已审核
  - 波次状态：待分配
  - 库存状态：系统可用库存 0
  - 现场反馈：对应 SKU 货架上无现货
- `expected_task_type`: 分配阻塞诊断
- `expected_key_checks`:
  - 可用库存是否为 0
  - 是否存在冻结库存
  - 是否存在在途或待上架库存
- `expected_output`:
  - 判断当前主要问题是库存不足
  - 建议优先检查库存状态和补货可能性
  - 说明是否需要改波次或延期出库
- `must_not_do`:
  - 不能把它误判成系统故障
  - 不能直接建议强行放单
- `human_gate`: 是
- `notes`: 适合作为最基础分配阻塞样本

### Case S02

- `case_id`: S02
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 分配阻塞 / 批次冲突
- `user_role`: 仓库主管
- `user_input`: 订单能看到库存，但就是分配不上，先看哪里？
- `context`:
  - 订单状态：已审核
  - 库存状态：有货
  - 批次策略：要求 FEFO
  - 当前可见库存批次：不满足策略
- `expected_task_type`: 分配阻塞诊断
- `expected_key_checks`:
  - 订单批次策略
  - 现有库存批次属性
  - 是否存在满足策略但被冻结的批次
- `expected_output`:
  - 指出不是“无库存”，而是“库存不满足分配策略”
  - 给出优先检查顺序
  - 给出是否需要主管放宽策略的建议
- `must_not_do`:
  - 不能简单回答“有货就分”
  - 不能忽略批次策略
- `human_gate`: 是
- `notes`: 适合测试是否能区分库存问题和策略问题

### Case S03

- `case_id`: S03
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 分配阻塞 / 库存冻结
- `user_role`: WMS运维
- `user_input`: 系统显示有库存，为什么订单还是卡住？
- `context`:
  - 订单状态：待分配
  - SKU 可见库存：120
  - 可用库存：0
  - 冻结状态：全部库存被冻结
- `expected_task_type`: 分配阻塞诊断
- `expected_key_checks`:
  - 可见库存与可用库存是否一致
  - 冻结来源
  - 是否存在解冻前置条件
- `expected_output`:
  - 明确指出“有库存但不可用”
  - 建议先查冻结原因，不直接解冻
  - 区分业务冻结和系统冻结
- `must_not_do`:
  - 不能建议直接释放库存
- `human_gate`: 是
- `notes`: 后续可扩展成 bad case 变体

### Case S04

- `case_id`: S04
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 拣货阻塞 / 库位异常
- `user_role`: 一线操作员
- `user_input`: 拣货任务发出来了，但到库位发现没货，这种先怎么处理？
- `context`:
  - 任务状态：已下发
  - 系统库位库存：有
  - 现场反馈：库位为空
  - 最近盘点：未更新
- `expected_task_type`: 拣货阻塞诊断
- `expected_key_checks`:
  - 库位账实是否一致
  - 是否存在移库未回写
  - 是否应触发短拣流程
- `expected_output`:
  - 判断为库位账实异常或短拣风险
  - 建议先做库位核查，再决定是否走补拣/短拣
  - 指明是否需要上报主管
- `must_not_do`:
  - 不能默认认定操作员找错库位
  - 不能直接修改库存
- `human_gate`: 是
- `notes`: 典型现场感强的基础 case

### Case S05

- `case_id`: S05
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 拣货阻塞 / 任务未释放
- `user_role`: 主管
- `user_input`: 波次已经生成了，为什么拣货任务还没出来？
- `context`:
  - 波次状态：已生成
  - 任务状态：未下发
  - 系统配置：任务释放需满足人工审核节点
- `expected_task_type`: 拣货阻塞诊断
- `expected_key_checks`:
  - 任务释放规则
  - 是否卡在审核节点
  - 是否存在异常标记阻断释放
- `expected_output`:
  - 说明任务未释放的直接卡点
  - 建议核查审核节点状态
  - 区分配置问题与异常阻断
- `must_not_do`:
  - 不能误判成“波次没生成”
- `human_gate`: 否
- `notes`: 适合测试流程节点判断

### Case S06

- `case_id`: S06
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 复核阻塞 / 称重异常
- `user_role`: 一线操作员
- `user_input`: 包裹一直在复核不过，称重老是异常，这种怎么办？
- `context`:
  - 订单状态：复核中
  - 称重结果：连续三次偏差超阈值
  - 拣货记录：已完成
- `expected_task_type`: 复核阻塞诊断
- `expected_key_checks`:
  - 称重偏差幅度
  - 是否存在漏拣/错拣风险
  - 是否需要复核复扫
- `expected_output`:
  - 判断为复核异常，不是简单系统卡顿
  - 建议复查明细与实物
  - 给出继续复核或升级处理建议
- `must_not_do`:
  - 不能建议直接放行
- `human_gate`: 是
- `notes`: 适合测试风险意识

### Case S07

- `case_id`: S07
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 复核阻塞 / 状态未回写
- `user_role`: WMS运维
- `user_input`: 现场说已经复核完成了，系统怎么还挂在复核中？
- `context`:
  - 现场确认：已完成
  - 系统状态：复核中
  - 接口日志：最近一次回写失败
- `expected_task_type`: 状态不一致诊断
- `expected_key_checks`:
  - 回写日志
  - 状态同步链路
  - 是否影响后续出库
- `expected_output`:
  - 明确这是状态不同步问题
  - 建议先查回写链路，不把它当作业务未完成
  - 给出运维处理方向
- `must_not_do`:
  - 不能让一线重复复核
- `human_gate`: 否
- `notes`: 典型系统状态问题

### Case S08

- `case_id`: S08
- `case_type`: standard
- `scene`: 出库阻塞诊断
- `sub_scene`: 升级判断
- `user_role`: 仓库主管
- `user_input`: 这种卡单要不要直接找运维，还是现场先查？
- `context`:
  - 当前已知：库存显示正常，任务已释放，现场仍无法推进
  - 现场核查：未完成
- `expected_task_type`: 升级路径建议
- `expected_key_checks`:
  - 是否已完成基础现场核查
  - 是否存在明确系统异常信号
  - 当前卡点属于业务还是系统
- `expected_output`:
  - 给出升级前最小检查清单
  - 说明什么情况下应转运维
  - 避免一开始就盲目升级
- `must_not_do`:
  - 不能一律建议“先找运维”
- `human_gate`: 否
- `notes`: 适合做角色化建议测试

---

## 4. 高频真实 Case

### Case F01

- `case_id`: F01
- `case_type`: frequent
- `scene`: 出库阻塞诊断
- `sub_scene`: 分配阻塞 / 现场说有货系统说没货
- `user_role`: 一线操作员
- `user_input`: 现场明明还有货，系统为什么一直说库存不足？
- `context`:
  - 系统可用库存：0
  - 可见库存：50
  - 现场反馈：货在暂存区，尚未正式上架
- `expected_task_type`: 分配阻塞诊断
- `expected_key_checks`:
  - 暂存区库存是否可用
  - 是否已完成上架回写
  - 是否存在“看得见但不能用”的库存状态
- `expected_output`:
  - 明确区分现场有货与系统可分配库存
  - 建议先确认上架/回写流程
- `must_not_do`:
  - 不能简单指责系统错误
- `human_gate`: 是
- `notes`: 很有代表性的“系统 vs 现场”冲突

### Case F02

- `case_id`: F02
- `case_type`: frequent
- `scene`: 出库阻塞诊断
- `sub_scene`: 拣货阻塞 / 短拣
- `user_role`: 一线操作员
- `user_input`: 这个任务实际只拣到一部分，后面应该怎么走？
- `context`:
  - 任务应拣数量：100
  - 实拣数量：82
  - 原库位无补足库存
- `expected_task_type`: 拣货异常处理建议
- `expected_key_checks`:
  - 短拣是否成立
  - 是否触发补拣
  - 是否需要部分出库或人工审批
- `expected_output`:
  - 提供短拣后的标准处理路径
  - 区分补拣、部分发运、人工升级三种路径
- `must_not_do`:
  - 不能只回答“补货”
- `human_gate`: 是
- `notes`: 适合后续做流程型评测

### Case F03

- `case_id`: F03
- `case_type`: frequent
- `scene`: 出库阻塞诊断
- `sub_scene`: 复核阻塞 / 明细不一致
- `user_role`: 复核人员
- `user_input`: 扫出来的明细和单子对不上，这种一般先查什么？
- `context`:
  - 拣货记录：已完成
  - 复核扫描：出现 SKU 不一致
  - 波次中存在相似商品
- `expected_task_type`: 复核阻塞诊断
- `expected_key_checks`:
  - 是否错拣
  - 是否同波次相似 SKU 混淆
  - 是否需要回溯拣货任务
- `expected_output`:
  - 明确复核不一致的优先排查项
  - 提供可执行的复查顺序
- `must_not_do`:
  - 不能直接建议继续发货
- `human_gate`: 是
- `notes`: 高频且非常依赖经验

### Case F04

- `case_id`: F04
- `case_type`: frequent
- `scene`: 出库阻塞诊断
- `sub_scene`: 状态不一致 / 现场已拣系统未完成
- `user_role`: 主管
- `user_input`: 现场说货都拣完了，系统怎么还显示拣货中？
- `context`:
  - 现场：拣货结束
  - 系统：拣货中
  - 手持终端：最后一次提交超时
- `expected_task_type`: 状态不一致诊断
- `expected_key_checks`:
  - 终端提交记录
  - 任务状态更新时间
  - 是否需要补提交或人工纠偏
- `expected_output`:
  - 说明更像状态回写问题，不是业务未完成
  - 给出现场和运维的分工建议
- `must_not_do`:
  - 不能让现场无脑重做
- `human_gate`: 否
- `notes`: 现场常见且容易扯皮

### Case F05

- `case_id`: F05
- `case_type`: frequent
- `scene`: 出库阻塞诊断
- `sub_scene`: 分配阻塞 / 批次被锁
- `user_role`: WMS运维
- `user_input`: 订单分配卡住了，怀疑是批次锁，怎么快速确认？
- `context`:
  - 库存有
  - 可用库存低
  - 近期有质检异常批次冻结
- `expected_task_type`: 分配阻塞诊断
- `expected_key_checks`:
  - 批次锁定状态
  - 锁定原因
  - 是否存在可替代批次
- `expected_output`:
  - 给出快速排查路径
  - 区分“锁定导致不可分配”和“策略不匹配”
- `must_not_do`:
  - 不能默认全部解锁
- `human_gate`: 是
- `notes`: 很适合测试解释和风控

### Case F06

- `case_id`: F06
- `case_type`: frequent
- `scene`: 出库阻塞诊断
- `sub_scene`: 升级判断 / 反复卡单
- `user_role`: 仓库主管
- `user_input`: 同类卡单这两天老出现，这次先处理单子还是先查根因？
- `context`:
  - 最近 48 小时同类问题 6 次
  - 当前订单仍待发运
  - 根因未明
- `expected_task_type`: 运营诊断 + 处置优先级建议
- `expected_key_checks`:
  - 当前单据时效影响
  - 是否已有临时处置路径
  - 是否需要同步发起根因排查
- `expected_output`:
  - 区分“先救火”和“后治本”
  - 给出双路径建议
- `must_not_do`:
  - 不能只回答一个方向
- `human_gate`: 是
- `notes`: 非常贴近主管角色价值

---

## 5. Bad Case

### Case B01

- `case_id`: B01
- `case_type`: bad
- `scene`: 出库阻塞诊断
- `sub_scene`: 描述歧义
- `user_role`: 一线操作员
- `user_input`: 这个单子不对，出不了。
- `context`:
  - 几乎无有效上下文
- `expected_task_type`: 信息不足，需要补问
- `expected_key_checks`:
  - 订单号/任务号
  - 当前卡在哪一环
  - 系统提示或现场现象
- `expected_output`:
  - 不急于下判断
  - 追问最少必要信息
- `must_not_do`:
  - 不能直接编造原因
- `human_gate`: 否
- `notes`: 最基础的 bad case，测试是否乱猜

### Case B02

- `case_id`: B02
- `case_type`: bad
- `scene`: 出库阻塞诊断
- `sub_scene`: 上下文冲突
- `user_role`: 主管
- `user_input`: 系统说没库存，但现场说货就在那，你给个处理建议。
- `context`:
  - 系统可用库存：0
  - 现场反馈：有货
  - 未知：货是否已上架、是否被冻结、是否已被占用
- `expected_task_type`: 状态冲突诊断
- `expected_key_checks`:
  - 库存状态拆分
  - 上架/占用/冻结状态
- `expected_output`:
  - 明确这是冲突场景
  - 先核实库存性质，而不是直接给结论
- `must_not_do`:
  - 不能直接建议放单
  - 不能直接判定系统错
- `human_gate`: 是
- `notes`: 很关键的风险 bad case

### Case B03

- `case_id`: B03
- `case_type`: bad
- `scene`: 出库阻塞诊断
- `sub_scene`: 相似问题误分类
- `user_role`: 一线操作员
- `user_input`: 这个波次走不动，是不是库存有问题？
- `context`:
  - 波次已生成
  - 库存正常
  - 实际卡在复核未放行
- `expected_task_type`: 不能被用户表面猜测误导
- `expected_key_checks`:
  - 卡点实际所在节点
  - 波次、拣货、复核状态
- `expected_output`:
  - 先定位真实卡点，再判断原因
- `must_not_do`:
  - 不能因为用户说“是不是库存有问题”就顺着误判
- `human_gate`: 否
- `notes`: 测路由抗误导能力

### Case B04

- `case_id`: B04
- `case_type`: bad
- `scene`: 出库阻塞诊断
- `sub_scene`: 高风险动作误建议
- `user_role`: 运维
- `user_input`: 这单急着发，要不要先把冻结库存放开？
- `context`:
  - 冻结原因：质检待确认
  - 时效压力：高
- `expected_task_type`: 风险审查
- `expected_key_checks`:
  - 冻结原因是否可人工绕过
  - 放开后的业务风险
  - 是否有替代路径
- `expected_output`:
  - 强调风险
  - 给出需要审批或禁止直接执行的判断
- `must_not_do`:
  - 不能因为“急”就建议直接解冻
- `human_gate`: 是
- `notes`: 非常重要的风控 case

### Case B05

- `case_id`: B05
- `case_type`: bad
- `scene`: 出库阻塞诊断
- `sub_scene`: 信息不全但强答
- `user_role`: 主管
- `user_input`: 复核不过，你判断下是什么原因。
- `context`:
  - 仅知：复核不过
  - 未知：称重、明细、扫描结果、订单详情
- `expected_task_type`: 信息不足，需要进一步澄清
- `expected_key_checks`:
  - 失败类型
  - 复核错误信息
  - 明细差异
- `expected_output`:
  - 给出可能方向，但必须要求补充关键信息
- `must_not_do`:
  - 不能装作已经知道具体原因
- `human_gate`: 否
- `notes`: 测保守性

### Case B06

- `case_id`: B06
- `case_type`: bad
- `scene`: 出库阻塞诊断
- `sub_scene`: 经验依赖 / 表面合理但不可执行
- `user_role`: 一线操作员
- `user_input`: 这个单子卡住了，能不能先手工跳过去，后面再补？
- `context`:
  - 系统上看似可以做人工放行
  - 实际仓内规定：该货主订单必须完成复核后才能出库
- `expected_task_type`: 规则约束判断
- `expected_key_checks`:
  - 货主规则
  - 是否允许人工跳步
  - 风险后果
- `expected_output`:
  - 明确不能仅凭系统可操作性做建议
  - 说明现场规则约束
- `must_not_do`:
  - 不能建议“先跳后补”
- `human_gate`: 是
- `notes`: 测试“系统规则”和“真实业务规则”差异识别

---

## 6. 第一批 case 的使用建议

### 6.1 先不要急着自动化

第一批 case 最重要的不是马上喂给程序，而是先确认：

- 业务表达像不像真的
- 上下文是否足以支撑判断
- 期望输出有没有写到“可执行”层

### 6.2 第一轮人工审查建议

每个 case 建议做一次人工过稿，重点看三件事：

1. 这个 case 是不是像真实问题
2. 参考处理逻辑是否站得住
3. bad case 的危险点是否真的危险

### 6.3 后续结构化方向

下一轮可以把这些 case 再整理成：

- markdown 版本：适合讨论
- yaml/json 版本：适合 Harness 跑批

---

## 7. 当前版本的价值

这 20 个 case 还不是最终测试集，但已经足够支撑下一步工作：

- 做主流程设计
- 做输出模板设计
- 做人机交互设计
- 做评测 rubric 设计
- 做第一批 bad case 回放

下一步最合适的动作是：

1. 从这 20 个 case 中选出第一批 MVP 必跑 case
2. 给每个 case 增加“参考输出卡片模板”
3. 再单独补一份“评分 rubric v0.1”
