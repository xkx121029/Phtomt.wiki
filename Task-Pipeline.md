# 任务流水线

一条指令从进来到结束，经过固定的七段。任何一段都能单独观测、单独超时、单独降级。

## 1. 入口归一

`IntentRouter` 把分享、深链、语音、输入框统一成同一份任务描述，避免同一需求因入口不同而行为不同。

## 2. 形态判定

`IntentRouter` 调模型完成分流（词表分不清“解释代码”与“改代码”）。`TaskKindDetector` 只做纯函数词表命中，输出 9 个标志（doc / openTarget / open / browse / fetch / assistant / chat / coding / known），用于裁剪提示词区块与注入附加指导；`known=false`（文本为空）时一律保留能力区块，避免误裁。

## 3. 上下文注入

`ContextInjector` 把三类信息拼进提示词：

- 记忆（`memory/PageMemoryRecorder`、`MemoryBrief`）
- 规则（`RuleScoper`，按作用域过滤）
- 环境事实（`DeviceFacts`：机型、系统版本、前台应用、可用通道）

## 4. 计划

`PlanningFlow` 负责：

- 歧义检测 → 向用户澄清（而不是猜）
- 计划生成 / 模板复用（`feature/task/TemplateMatcher`）
- 需要用户批准的动作先走 `UserGate`
- 计划落成步骤序列交给循环

## 5. 主循环

`loop/` 下三段式，每步都完整走一遍：

| 阶段 | 做什么 | 关键文件 |
|---|---|---|
| 观察 | 取页面元素树、截图、前台应用 | `ObservationPhase`、`PageAnnotator`、`ForegroundProbe` |
| 决策 | 组装提示词、请求模型、解析动作 | `DecisionPhase`、`AgentResponseParser` |
| 执行 | 翻译成设备操作并下发 | `ExecutionPhase`、`IntentTranslator`、`IntentResolver`、`ExecutionCore` |

## 6. 验证与降级

- `VerifyRules` 判断这一步是否真的生效（页面指纹变化、目标控件状态）。
- 失败按 `DegradationPolicy` 逐级降级；`ChannelLadder` 决定换哪条通道；`LoopGuard` 拦截重复动作。
- `SensitiveInput` 对密码类输入做特殊处理（不落日志、不截图留存）。

## 7. 收尾

`TaskFinalizer` 汇总结果、写任务记录；失败或降级原因通过 `TaskNoticeStore` 交给界面（契约见仓库 `docs/task-notice-contract.md`）。`StageTiming` 记录各阶段耗时，用于排查“慢在哪”。

## 观测点

| 想看什么 | 看哪里 |
|---|---|
| 每步决策与动作 | 应用内 debug 执行流视图 |
| 耗时分布 | `StageTiming` 采样 |
| 通道失败 | `ChannelPolicy` 日志 |
| 为什么被降级 | `TaskNoticeStore` + `DegradationPolicy` |
