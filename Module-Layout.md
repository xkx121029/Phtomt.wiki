# 模块与目录

## Gradle 模块（14）

| 模块 | 目录 | 类型 | 说明 |
|---|---|---|---|
| `:app` | `app/` | application | 主应用，`applicationId = com.phoneagent` |
| `:provider` | `provider/` | application | 设备能力 APK，三通道 |
| `:provider-api` | `provider-api/` | library | AIDL + Parcelable 契约 |
| `:env` | `env/` | application | 编码环境 APK，targetSdk 28 |
| `:env-api` | `env-api/` | library | `IEnvProvider` 契约 |
| `:shizuku-aidl` | `third_party/shizuku/api/aidl` | library | IShizukuService 等 AIDL |
| `:shizuku-shared` | `third_party/shizuku/api/shared` | library | 客户端共享层 |
| `:shizuku-api` | `third_party/shizuku/api/api` | library | Shizuku/Sui 门面 |
| `:shizuku-provider` | `third_party/shizuku/api/provider` | library | ShizukuProvider |
| `:shizuku-common` | `third_party/shizuku/common` | library | BuildUtils/OsUtils |
| `:shizuku-starter` | `third_party/shizuku/starter` | library | UserService 启动器 |
| `:shizuku-server-shared` | `third_party/shizuku/api/server-shared` | library | 服务端公共层 |
| `:shizuku-rish` | `third_party/shizuku/api/rish` | library | Java 层 rish（已裁原生 so） |
| `:shizuku-server` | `third_party/shizuku/server` | library | ShizukuService 主入口 |

`provider`/`env` 的 APK **不进主应用构建依赖**，而是作为静态资产放在 `app/src/{debug,release}/assets/{provider,env}/`；改完源码要跑 `:app:syncProviderAssets` / `:app:syncEnvAssets`。

## 主应用包结构（`app/src/main/java/com/phoneagent/`）

```
core/      ai, log, notify, perf, security, text, window
data/      export, prefs, store
device/    a11y, capability, clock, ops, perception, provider, screen, shell, vision
domain/    model, rules
engine/    coding, connect, context, decision, docs, execution, loop, memory,
           network, perception, perf, planning, prompt, runtime, skill
feature/   adskip, agentdoc, assistant, browser, document, edge, entry, mcp,
           notify, skill, task, test, update
coding/    agent, device, env, skill
overlay/   浮层服务
ui/        agent, browser, chat, coding, components, debug, home, icons, memory,
           model, onboarding, settings, skill, test, theme, voice, workbench
di/        Koin 装配
```

## 目录职责（复刻时按此建目录）

| 目录 | 放什么 |
|---|---|
| `core/` | 跨模块基础设施：AI 客户端、日志、通知、性能采样、安全、文本、窗口 |
| `data/` | 持久化：`prefs`（DataStore）、`store`（实体存储）、`export` |
| `device/` | 设备能力封装：无障碍、能力探测、时钟、操作、感知、Provider 客户端、投屏、shell、视觉 |
| `domain/` | 纯模型与规则，不含 Android API |
| `engine/` | 决策核心：连接、上下文、决策、文档、执行、循环、记忆、网络、感知、计划、提示词、运行时、技能 |
| `feature/` | 面向用户的功能：广告跳过、Agent 文档、助理、浏览器、文档、边缘光效、入口、MCP、通知、技能、任务、测试、更新 |
| `coding/` | 编码运行时编排：agent、设备桥、env 客户端、技能 |
| `overlay/` | 悬浮窗、光标、页面标记、磁贴、桌面组件 |
| `ui/` | Compose 页面与主题；`components/` 是复用组件，`theme/` 是四条主题轴 |
| `di/` | `AppModule`：所有单例与 ViewModel 装配处 |

## 依赖方向

`ui → feature/engine → device/data → domain`；`domain` 不反向依赖。Provider/env 只通过 AIDL 接口通信，主应用代码里不允许出现 `provider` 模块的实现类引用。

## 第三方源码

- `third_party/shizuku/`：Shizuku 客户端 + server，供 APK 内 `app_process` 拉起。
- 端侧视觉：`app/src/main/cpp`（JNI 垫片）+ `jniLibs` 里的 llama/mtmd/ggml。
