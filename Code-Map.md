# 代码导读

按“读它为了知道什么”组织。路径均相对 `app/src/main/java/com/phoneagent/`（特殊标注除外）。

## 建议阅读顺序

1. `engine/runtime/EngineLimits.kt` —— 所有行为阈值，先建立数值感
2. `engine/loop/TaskRunner.kt` → `StepRunner.kt` —— 主循环骨架
3. `engine/loop/ObservationPhase.kt` / `DecisionPhase.kt` / `ExecutionPhase.kt` —— 三段各做什么
4. `engine/execution/ExecutionCore.kt` —— 动作如何真正下发
5. `engine/execution/ChannelPolicy.kt` / `ChannelLadder.kt` —— 通道如何选与降级
6. `engine/runtime/LoopGuard.kt` —— 卡住时如何自救
7. `device/provider/ProviderManager.kt` —— 跨进程怎么连
8. `coding/CodingRuntimeManager.kt` —— 编码链路怎么起

## engine/loop（9 个文件）

| 文件 | 读它为了知道 |
|---|---|
| `TaskRunner.kt` | 主循环边界；`maxSteps <= 0` 表示不设上限 |
| `StepRunner.kt` | 单步如何串起观察/决策/执行 |
| `ObservationPhase.kt` | 页面快照、前台判定、元素树获取 |
| `DecisionPhase.kt` | 提示词组装、模型调用、响应解析、超时降级 |
| `ExecutionPhase.kt` | 动作翻译、执行、完成复核（`FINISH_RECHECK_SETTLE_MS`） |
| `AfterObservation.kt` | 观察后的差异裁剪（节点 24 / 标签 8 / 文本 900 字符） |
| `StepBudget.kt` | 单步 60s 预算如何计时 |
| `StepOutcome.kt` | 每步结果的三态定义 |
| `StepSession.kt` | 单次任务的会话状态 |

## engine/execution（18 个文件）

| 文件 | 读它为了知道 |
|---|---|
| `ExecutionCore.kt` | 执行总入口：启动、点击、输入、滑动、按键、截图 |
| `ClickRunner.kt` | 点击的三级策略：活节点直点 → 手势 → 滚动查找 |
| `IntentTranslator.kt` / `IntentResolver.kt` | 模型意图 → 具体动作；缺参补全 |
| `VerifyRules.kt` | 执行后如何验证（3 次重试、400ms 稳定期） |
| `VerifiedClickExecutor.kt` | 点击后迟确认（900ms） |
| `ChannelPolicy.kt` | 动作 → 目标 → 候选通道（唯一登记口径） |
| `ChannelLadder.kt` | 按健康度排序尝试，三态结果（已交付/已交付未确认/未交付） |
| `DegradationPolicy.kt` | 六种降级触发原因与用户可见说明 |
| `CompletionEvidence.kt` | 完成证据复核（拒绝 1 次） |
| `InputCommitRules.kt` | 输入必须提交（拒绝 2 次、待提交 3 步过期） |
| `SensitiveInput.kt` | 密码类输入的特殊处理 |
| `ActionMode.kt` | 保守/标准等动作模式 |
| `CapabilityManager.kt` | 能力探测与门控 |
| `ClickGeometry.kt` | 坐标换算与安全边距 |
| `AppNameResolver.kt` | 应用名 → 包名 |
| `ClockFallback.kt` | 闹钟/计时的兜底与 90s 容差 |
| `ShellRules.kt` | shell 通道选择 |
| `IntentTranslator` 常量 | `KIND_ALL` 等 |

## engine/runtime（15 个文件）

`EngineLimits`（阈值）、`LoopGuard`（护栏）、`EngineStore`（跨步状态）、`TaskFinalizer`（收尾）、`TaskLifecycle`（生命周期）、`UserGate`（用户确认）、`TaskNoticeStore`（降级提示出口）、`TelemetryRecorder`（采样）、`StepObserver`（步骤观测）、`UiBridge`（引擎→UI）、`AssistantRolePlan`、`ExecutionFeedback`、`StepTexts`、`DecisionTimeoutExhaustedException`。

## engine/decision 与 planning

| 文件 | 读它为了知道 |
|---|---|
| `decision/DecisionConfig.kt` | 决策配置 |
| `decision/DecisionPolicy.kt` | 端侧/云端选择，`LOCAL_LOOP_REVIEW_THRESHOLD=5` |
| `decision/VisionResultCache.kt` | 视觉结果缓存 |
| `planning/PlanningFlow.kt` | 歧义→澄清→计划→批准 |

## 其他 engine 子包

| 包 | 代表文件 / 读它为了知道 |
|---|---|
| `engine/` 根 | `AgentEngine.kt`（总控，3000+ 行，先看 `PlanPhase` 与 `runInner`）、`AgentPrompts.kt`（提示词门面）、`AgentResponseParser.kt`（解析与记忆提炼，3 条上限、置信度 0.7）、`IntentRouter.kt`、`DeviceFacts.kt`（300 应用上限）、`MemoryBrief.kt`（600 字符简报） |
| `context/` | 上下文注入与环境事实 |
| `memory/` | `PageMemoryRecorder` 等记忆写入 |
| `docs/` | `MethodDocRetriever`、`RuleScoper` |
| `prompt/` | `PromptCatalog` / `PromptBodies` / `PromptAssembler` |
| `network/` | `FeedbackReporter`（采样上限见行为参数页） |
| `perf/` | `StageTiming` |
| `skill/` | 技能目录、参数推断、宏展开 |
| `connect/` | 模型连接测试与模型列表 |
| `coding/` | `CodingAgentBridge`（端口 19090 对侧、250ms 轮询、30s 连接超时） |

## device

| 子包 | 读它为了知道 |
|---|---|
| `provider/` | `ProviderManager`：安装引导、版本比对、AIDL 绑定、自检 |
| `shell/` | `ShizukuManager`、`ShizukuBootstrap`、`TermuxBridge`、`WirelessAdbPairingFlow`、`AdbStatus` |
| `perception/` | `PageAnnotator`、`ControlTreeBuilder`、`PageFingerprint`、`ForegroundProbe` |
| `ops/` | 文件/应用/系统操作，参数走 `OpsArgs` |
| `a11y/` | 无障碍服务与执行器 |
| `screen/` | 投屏与截图 |
| `vision/` | 端侧视觉（llama/mtmd） |
| `clock/` | 闹钟与计时 |
| `capability/` | `DeviceCapability` / `DeviceCapabilitySnapshot` |

## 其他

| 包 | 代表文件 |
|---|---|
| `data/prefs` | `AppSettings`、`AgentSurface` |
| `data/store` | 记忆、任务、文档存储 |
| `domain/model` | 动作类型、计划、步骤模型 |
| `domain/rules` | `EngineRules`（温度等单一事实来源） |
| `di/` | `AppModule`（全部单例装配） |
| `coding/` | `CodingAgentService`、`CodingRuntimeManager`、`HostBridgeServer`、`env` 客户端 |
| `overlay/` | `FloatingWindowService`、`CursorOverlayService`、`PageMarkOverlayService`、`AgentTileService` |
| `ui/` | 按页面分包，入口 + `*Visual` + `components` |

## 修改前必读

| 要改什么 | 先读 |
|---|---|
| 阈值/超时 | `EngineLimits` 与对应 Phase，确认不是被别处引用 |
| 通道顺序 | `ChannelPolicy`（唯一口径）与 `ChannelLadder` |
| 提示词 | `PromptCatalog` + `PromptAssembler` + `tests/` |
| AIDL | 两端 `-api` 模块，改完同时升 `apiVersion` |
| 版本号 | 根 `build.gradle.kts`，不要在子模块算 |
| 运行时资产 | `tool/bundle_host.mjs`、`bundle_runtime.py`，改完重新生成并提交 |
