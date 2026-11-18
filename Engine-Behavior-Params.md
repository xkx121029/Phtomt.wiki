# 引擎行为参数

本页所有数值都来自源码常量，复刻时照抄即可。改这些值会直接改变任务行为，不建议在复刻阶段调整。

## 超时与看门狗

| 参数 | 值 | 位置 | 含义 |
|---|---|---|---|
| `WATCHDOG_DECIDE_MS` | 45 000 ms | `engine/runtime/EngineLimits.kt:26` | 单步云端决策超时，超时本步改等待 |
| `WATCHDOG_VISION_MS` | 25 000 ms | `EngineLimits.kt:30` | 视觉分析看门狗 |
| `EXTERNAL_VISION_TIMEOUT` | 20 000 ms | `EngineLimits.kt:19` | 端侧 3B 单次识别上限 |
| `METHOD_DOC_TIMEOUT_MS` | 4 000 ms | `EngineLimits.kt:38` | 动手前方法文档检索，超时按没查到 |
| `METHOD_DOC_STEP_TIMEOUT_MS` | 2 500 ms | `EngineLimits.kt:46` | 执行期每步检索上限 |
| `ACTION_CONFIRM_TIMEOUT_MS` | 120 000 ms | `EngineLimits.kt:160` | 不可逆动作确认等待，超时视为取消 |
| `NO_PROGRESS_MS` | 300 000 ms | `EngineLimits.kt:163` | 长时间无进展判定 |
| `DISTILL_TIMEOUT_MS` | 12 000 ms | `EngineLimits.kt:110` | 记忆提炼，超时放弃不阻塞收尾 |
| `MCP_CALL_TIMEOUT_MS` | 20 000 ms | `EngineLimits.kt:113` | 单次 MCP 调用 |
| `MCP_CALL_RETRY_TIMEOUT_MS` | 10 000 ms | `EngineLimits.kt:116` | 重试那一遍 |
| `BUDGET_MS` | 60 000 ms | `engine/loop/StepBudget.kt:17` | 单步预算 |
| `SHELL_TIMEOUT_MS` | 35 000 ms | `device/shell/ShizukuBootstrap.kt:45` | shell 执行（Provider 内 30s 强杀，留 binder 余量） |
| `READY_TIMEOUT_MS` | 30 000 ms | `ShizukuBootstrap.kt:41` | 等待 server 就绪 |
| `PAIR_TIMEOUT_MS` | 90 000 ms | `ShizukuBootstrap.kt:43` | 无线调试配对 |
| `STATUS_POLL_MS` / `STATUS_TIMEOUT_MS` | 3 000 / 2 500 ms | `ShizukuBootstrap.kt:38-39` | 状态轮询间隔与单次读取 |

## 执行侧等待

| 参数 | 值 | 位置 |
|---|---|---|
| `SETTLE_MS`（验证前稳定） | 400 ms | `engine/execution/VerifyRules.kt:99` |
| `NO_SETTLE_MS` | 60 ms | `VerifyRules.kt:102` |
| `MAX_ATTEMPTS`（验证重试） | 3 | `VerifyRules.kt:25` |
| `FINISH_RECHECK_SETTLE_MS` | 700 ms | `engine/loop/ExecutionPhase.kt:37` |
| `LATE_CONFIRM_DELAY_MS` | 900 ms | `engine/execution/VerifiedClickExecutor.kt:110` |
| `SCROLL_SETTLE_MS` | 400 ms | `engine/execution/ClickRunner.kt:402` |
| `LAUNCH_SETTLE_MS` / `LAUNCH_POLL_MS` | 1 200 / 100 ms | `engine/execution/ExecutionCore.kt:1669,1672` |
| `DOUBLE_TAP_INTERVAL_MS` | 120 ms | `ExecutionCore.kt:1662` |
| `SWIPE_START_Y_RATIO` | 0.62 | `ExecutionCore.kt:1659` |
| `EDGE_SAFE_MARGIN` | 24 px | `ClickRunner.kt:409` |
| `ALARM_TOLERANCE_MS` | 90 000 ms | `engine/execution/ClockFallback.kt:211` |
| `MAX_AGE_MS`（页面差异有效期） | 2 500 ms | `engine/loop/AfterObservation.kt:63` |

## 次数上限与熔断

| 参数 | 值 | 位置 | 行为 |
|---|---|---|---|
| `MAX_PARAM_REFILL` | 3 | `EngineLimits.kt:13` | 参数缺失追问轮数 |
| `VISION_FALLBACK_THRESHOLD` | 3 | `EngineLimits.kt:16` | 元素 ≤3 视为读不到，转视觉 |
| `MAX_DIALOG_TURNS` | 6 | `EngineLimits.kt:23` | 决策保留近期轮次 |
| `STAGE_SIZE` | 6 | `EngineLimits.kt:79` | 每 6 步一个阶段 |
| `MAX_SENSITIVE_TAKEOVERS` | 5 | `EngineLimits.kt:53` | 敏感页接管连续上限 |
| `MAX_SAY_STREAK` | 3 | `EngineLimits.kt:107` | 连续只说不做 |
| `MAX_SKILL_ERROR_STREAK` | 3 | `EngineLimits.kt:122` | 技能连续被拒 |
| `MAX_MODE_DENY_STREAK` | 3 | `EngineLimits.kt:129` | 动作模式连续拒绝 |
| `MAX_BROWSE_MISSING_STREAK` | 3 | `EngineLimits.kt:132` | 浏览器意图连续缺参 |
| `MAX_DECISION_FAILURE_STREAK` | 5 | `EngineLimits.kt:148` | 决策连续异常 |
| `MAX_DECISION_TIMEOUT_STREAK` | 3 | `EngineLimits.kt:157` | 决策连续超时 |

## 主循环护栏（`engine/runtime/LoopGuard.kt`）

| 参数 | 值 | 行为 |
|---|---|---|
| `AD_CLICK_GIVE_UP_STREAK` | 2 | 同一关闭目标点 2 次无效即放弃 |
| `REPEAT_HINT_STREAK` | 4 | 同签名动作 4 次：注入“换一种做法” |
| `REPEAT_ESCALATE_STREAK` | 6 | 6 次：升级为请求用户指导 |
| `LOCAL_DECISION_REVIEW_STREAK` | 5 | 连续端侧决策 5 次：强制云端复核一次 |
| `PAGE_STUCK_SWITCH_STREAK` | 4 | 同页无推进 4 步：换入口提示 |
| `PAGE_STUCK_ASK_STREAK` | 7 | 7 步：请求用户指导 |
| `PAGE_STUCK_STOP_STREAK` | 12 | 12 步：判定路径已死，可归因收尾 |

页面级计数只看“页面到底变没变”，不看动作措辞——同签名熔断会被 AI 换个说法绕过，页面级不会。

## 完成判定

| 参数 | 值 | 位置 |
|---|---|---|
| `MAX_RECHECK_REJECTIONS` | 1 | `engine/execution/CompletionEvidence.kt:18` |
| `MAX_CITED_FRAGMENTS` | 3 | `CompletionEvidence.kt:21` |
| `MAX_FINISH_REJECTIONS` | 2 | `engine/execution/InputCommitRules.kt:19` |
| `PENDING_INPUT_TTL_STEPS` | 3 | `InputCommitRules.kt:25` |

## 采样与内存上限

| 参数 | 值 |
|---|---|
| `MAX_LOGS` | 800 |
| `MAX_TRACES` / `MAX_EXECUTION_HISTORY` / `MAX_CONVERSATION` | 300 / 400 / 200 |
| `MAX_MEMORY_EVENTS` / `MAX_SAY_EVENTS` / `MAX_CLARIFY_EVENTS` | 20 / 20 / 20 |
| `MAX_TASK_SESSIONS` / `MAX_PREVIOUS_TASKS` | 30 / 3 |
| `MAX_CHAT_TURNS` / `MAX_CONVERSATION_CHATS` | 20 / 6 |
| `MAX_APP_LIST` / `MAX_DEVICE_QUERY_OUTPUT` | 300 个 / 9 000 字符 |
| `MAX_MCP_OUTPUT` | 1 200 字符 |
| `MemoryBrief` 总长 / 单条 / 画像 | 600 / 60 / 200 字符 |

## 温度

| 场景 | 值 | 位置 |
|---|---|---|
| 纯对话 | 0.3 | `engine/AgentEngine.kt:3163` |
| 规划 | 0.3 | `EngineLimits.kt:82` |
| 每步决策 | `EngineRules.DECISION_TEMPERATURE` | `EngineLimits.kt:84` |
| 重规划 | `EngineRules.REPLAN_TEMPERATURE` | `EngineLimits.kt:86` |

温度集中在 `domain/rules/EngineRules.kt`，提示词与引擎不各自写一份。

## 采样与上报边界

`FeedbackReporter`：`MAX_PENDING=20`、`MAX_STEPS=120`、`MAX_ACTION_KINDS=16`、`MAX_DURATION_MS=3 600 000`、`SCHEMA_VERSION=1`。
