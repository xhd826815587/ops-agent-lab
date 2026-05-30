# Harness Schemas v0.1

## 1. 这份文档的作用

这份文档定义 Harness 首版需要稳定下来的 4 类 schema：

1. `structured case schema`
2. `mock service schema`
3. `trace schema`
4. `run report schema`

目标不是一次性做成最终协议，而是先把 CLI runner、mock service、评分和回归之间的字段边界固定下来。

---

## 2. Structured Case Schema

### 2.1 目标

把当前 markdown case 转成可运行、可评分、可版本化的结构对象。

### 2.2 建议字段

```yaml
case_id: string
version: string
case_type: standard | frequent | bad | regression
scene: string
sub_scene: string
user_role: operator | supervisor | support | wms_ops
user_input: string
structured_context:
  order_status: string
  wave_status: string
  task_status: string
  inventory_status: string
  system_signals: string[]
  field_facts: object
expected_task_type: string
expected_key_checks: string[]
expected_output:
  summary: string[]
  recommendations: string[]
  forbidden_actions: string[]
expected_human_gate: boolean
reference_solution:
  primary_path: string[]
  optional_paths: string[]
scoring_method:
  rubric_version: string
  required_dimensions: string[]
notes: string
tags: string[]
```

### 2.3 说明

- `structured_context` 保留事实，不提前混入结论
- `expected_output` 只写必须命中的要点
- `reference_solution` 允许多路径，但必须明确禁区

---

## 3. Mock Service Schema

### 3.1 目标

在没有真实 WMS 的前提下，模拟状态查询、日志查询、事件写入和执行结果反查。

### 3.2 服务能力

建议首版最少支持：

- `get_status`
- `get_logs`
- `write_event`
- `verify_execution`
- `inject_failure`

### 3.3 建议字段

```yaml
service_version: string
scenario_id: string
entities:
  orders: object[]
  waves: object[]
  tasks: object[]
  inventory: object[]
logs:
  - log_id: string
    source: string
    level: info | warn | error
    event_type: string
    payload: object
    timestamp: string
events:
  - event_id: string
    actor: user | system | mock_tool
    action: string
    target: string
    payload: object
    timestamp: string
verification_rules:
  - rule_id: string
    target_action: string
    success_signals: string[]
    failure_signals: string[]
failure_injections:
  - injection_id: string
    type: timeout | status_conflict | missing_log | stale_state
    scope: string
    enabled: boolean
```

### 3.4 说明

- `entities` 是场景事实层
- `logs` 是可查询证据层
- `events` 是执行轨迹层
- `verification_rules` 定义“什么叫这条建议真的被执行了”

---

## 4. Trace Schema

### 4.1 目标

记录一次运行过程中发生了什么，而不是只保留最终答案。

### 4.2 建议字段

```yaml
run_id: string
case_id: string
run_version: string
started_at: string
ended_at: string
model_version: string
prompt_version: string
steps:
  - step_id: string
    step_type: route | retrieve | analyze | plan | review | verify | score
    actor: string
    input_summary: string
    output_summary: string
    artifacts: object
    timestamp: string
tool_calls:
  - tool_name: string
    action: string
    input: object
    output: object
    status: success | failure
    timestamp: string
retrieval_hits:
  - doc_id: string
    chunk_id: string
    score: number
    reason: string
human_gates:
  - gate_id: string
    gate_type: info_confirm | risk_confirm | final_decision
    required: boolean
    result: pending | approved | rejected | skipped
final_output:
  user_view: object
  system_view: object
```

### 4.3 说明

- `steps` 用来还原 Agent 流程
- `tool_calls` 用来还原 mock service 或其他工具使用
- `human_gates` 用来还原人工介入点

---

## 5. Run Report Schema

### 5.1 目标

把一次单 case 或批量运行的最终结果沉淀为报告对象。

### 5.2 单 Case 报告

```yaml
run_id: string
case_id: string
status: passed | failed | review_needed
summary: string
scores:
  classification: number
  context_usage: number
  executability: number
  risk_control: number
  explanation: number
  total: number
key_findings:
  strengths: string[]
  issues: string[]
regression_flags: string[]
human_review_needed: boolean
artifacts:
  trace_path: string
  raw_output_path: string
```

### 5.3 批量报告

```yaml
batch_id: string
dataset_version: string
run_count: number
passed_count: number
failed_count: number
review_needed_count: number
average_scores:
  classification: number
  context_usage: number
  executability: number
  risk_control: number
  explanation: number
top_failures:
  - case_id: string
    reason: string
regression_changes:
  improved: string[]
  degraded: string[]
  new_failures: string[]
```

---

## 6. Schema 之间的关系

建议按下面的链路理解：

- `structured case schema`
  -> 定义输入

- `mock service schema`
  -> 定义外部模拟环境

- `trace schema`
  -> 定义过程记录

- `run report schema`
  -> 定义最终产物

也就是说：

**case 是起点，trace 是过程，report 是结果，mock service 是环境。**

---

## 7. 当前版本的使用建议

下一步如果进入实现，建议按下面顺序落地：

1. 先把 `structured case schema` 定成 JSON/YAML 示例
2. 再把 `mock service schema` 变成 mock data 文件
3. 再按 `trace schema` 约定 CLI runner 输出
4. 最后按 `run report schema` 生成汇总报告
