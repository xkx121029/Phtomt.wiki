# 运行时契约

主应用与两个外置 APK 之间只有 AIDL，不共享实现类。复刻时先落契约，再写实现。

## `provider-api`（设备能力）

接口：`com.phoneagent.provider.IDeviceProvider`，文件 `provider-api/src/main/aidl/com/phoneagent/provider/IDeviceProvider.aidl`。

### 方法清单

| 分组 | 方法 |
|---|---|
| 版本 | `int apiVersion()` |
| 通道状态 | `boolean isA11yEnabled()`、`boolean isA11yConnected()`、`int shizukuState()`、`boolean shizukuRequestPermission()`、`boolean termuxInstalled()`、`boolean termuxPermissionGranted()` |
| 读屏 | `String captureScreen()`、`String captureScreenOnDisplay(int displayId)`、`byte[] takeScreenshot()` |
| 大数据分片 | `int beginPayload(int kind)`、`int payloadLength(int token)`、`byte[] readPayload(int token, int offset, int maxBytes)`、`void endPayload(int token)` |
| 定位与动作 | `String hitTest(int x, int y)`、`int[] liveCenter(in A11ySelector selector)`、`boolean globalAction(int action)` |
| 交接 | `String handoffToAssistant(String text)`、`String adbStatus()` |
| 看护 | `boolean setWatchdogConfig(boolean enabled, boolean autoRepairA11y, boolean autoRepairShizuku)`、`String watchdogStatus()` |

### Parcelable

- `A11ySelector`：无障碍选择器（在 AIDL 中 `parcelable` 声明，字段在对应数据类）。
- `ActionResult`：动作结果。
- `ShellResultParcel`：shell 执行结果。

分片协议是硬要求：截图与页面 JSON 可能超过 Binder 1 MB 限制，必须走 `beginPayload/readPayload/endPayload`。

## `env-api`（编码环境）

接口 `IEnvProvider`（`env-api/src/main/aidl/com/phoneagent/env/IEnvProvider.aidl`）：

| 方法 | 说明 |
|---|---|
| `int apiVersion()` | 契约版本，增删方法时递增 |
| `boolean linuxReady()` | PRoot + rootfs 是否已装配 |
| `String stateJson()` | 工具链状态（JSON） |
| `oneway void run(String requestJson, IEnvCallback callback)` | 启动安装或构建 |
| `oneway void cancel()` | 中断下载/安装/构建 |

回调 `IEnvCallback`：`onStep`、`onLog`、`onFinished`（单向，不阻塞）。

## 权限与绑定

| 权限 | 用途 |
|---|---|
| `android.permission.INTERNET` / `ACCESS_NETWORK_STATE` | 模型与下载 |
| `POST_NOTIFICATIONS` | 任务通知 |
| `FOREGROUND_SERVICE` 系列（MEDIA_PROJECTION / SPECIAL_USE / DATA_SYNC） | 投屏、浮窗、编码服务 |
| `SYSTEM_ALERT_WINDOW` | 浮层 |
| `WRITE_SETTINGS` | 系统设置类操作 |
| `QUERY_ALL_PACKAGES` | 应用清单 |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | 长任务稳定 |
| `REQUEST_INSTALL_PACKAGES` | 应用内更新 |
| `MANAGE_EXTERNAL_STORAGE`、`READ/WRITE_EXTERNAL_STORAGE` | 文件任务 |
| `RECORD_AUDIO` | 语音入口 |
| `com.phoneagent.permission.BIND_PROVIDER` | 绑定 Provider（不声明会 `SecurityException`） |
| `com.phoneagent.permission.BIND_ENV` | 绑定 env（同上） |

`<queries>` 中显式声明 `com.phoneagent.provider` 与 `com.phoneagent.env`，否则 Android 11+ 看不到这两个包。

## Manifest 组件（主应用）

| 类型 | 组件 |
|---|---|
| Application | `.PhoneAgentApp`（`allowBackup=false`、`usesCleartextTraffic=false`） |
| Activity | `.ui.MainActivity`、`.ui.voice.VoiceDemoActivity`、`.coding.EditorActivity`、`.coding.PreviewActivity` |
| Service | `.device.screen.ScreenSharingService`、`.overlay.FloatingWindowService`、`.coding.CodingAgentService`、`.overlay.CursorOverlayService`、`.overlay.PageMarkOverlayService`、`.overlay.AgentTileService`、`.feature.edge.EdgeLightingService`、`.feature.notify.AgentNotificationListener`、`.feature.assistant.HpaVoiceInteractionService`、`.feature.assistant.HpaVoiceInteractionSessionService`、`.feature.assistant.HpaRecognitionService` |
| Receiver | `.overlay.AgentStatusWidgetProvider`（桌面组件） |

`MainActivity` 的 intent-filter 覆盖：桌面启动、`VIEW` 深链、`SEND` / `SEND_MULTIPLE` 分享、`PROCESS_TEXT` 划词。

## 复刻检查

1. 两个 `-api` 模块能被 `:app` 与对应 APK 同时依赖；
2. `aidl = true` 已开启；
3. 绑定前检查目标包已安装且版本匹配；
4. 大对象一律走分片，不要直接 `byte[]` 返回整页数据。
