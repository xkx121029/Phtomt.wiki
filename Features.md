# 功能总览

## 三种任务形态

| 形态 | 触发条件 | 执行者 |
|---|---|---|
| 手机操控 | 需要读屏、点击、滑动、输入、打开应用 | Provider 通道（无障碍 / Shizuku / Termux） |
| 编码委托 | 需要写代码、跑命令、改文件 | 设备内编码运行时（env + Node） |
| 纯对话 | 问答、解释、写作，不需要动设备 | 模型直接回答 |

形态判定由 `IntentRouter` 结合模型完成（词表分不清“解释这段代码”该答还是该动手）。`TaskKindDetector` 是**提示词裁块的唯一判定点**：它只输出 doc / open / browse / fetch / assistant / chat / coding 等命中标志，决定注入或裁掉哪些提示区块，**不决定走哪条链路**。

## 设备操作能力

按领域拆在 `device/ops/` 下，由 `DeviceOpsChannel` 统一分发：

- **应用**：启动、停止、查看已安装清单
- **界面**：点击、长按、滑动、输入、返回、截图
- **文件**：读写、列举、查找、复制
- **闹钟 / 计时器**：创建、查询、取消（`ClockChannel`）
- **日历**：事件读写
- **系统**：音量、亮度、网络、通知等

所有参数走 `OpsArgs` 统一解析，Shell 参数走 `ShellQuote`，避免拼接注入。

## 感知与验证

- `PageAnnotator` 给控件分配语义 ID，`ControlTreeBuilder` 构建可控树，`PageFingerprint` 判断页面是否变化。
- `ForegroundProbe` 用 UsageStats 交叉验证前台应用，防止误判。
- `VerifyRules` 在每步执行后判定是否达成，失败按 `DegradationPolicy` 降级重试。
- `LoopGuard` 防止连续重复动作原地打转。

## 编码能力

- 随包 `libnode.so` + `libicu*` + `assets/agent-host/host-stdio.js` 组成运行时闭包。
- env 组件提供 PRoot + Alpine + 工具链，主应用通过 AIDL 调用。
- 内置编辑器 / 预览（`EditorActivity`、`PreviewActivity`），可在手机上直接看产物。

详见 [编码运行时](Coding-Runtime)。

## 扩展能力

- **技能 / 宏**：`SkillRegistry`、`MacroStepExpander`，支持随包技能与用户技能。
- **MCP**：`McpManager` 管理服务端，`McpRetryPolicy` 处理重试，带市场页。
- **浏览器**：`BrowserChannel` 支持无头导航、交互、读取。
- **数字助理**：可作为系统助理（`VoiceInteractionService`），支持语音入口与分享入口。
- **通知**：`NotificationListenerService` 汇总通知流，供任务引用。
- **文档**：`DocumentEngine` 落盘并在页内预览。
- **更新**：官网版本查询与安装。

## 可选构建模块

`config/build-modules.properties` 控制 Vue / Git / GitHub 等模块是否打进包，默认关闭以控制体积。说明见仓库 `docs/build-modules.md`。
