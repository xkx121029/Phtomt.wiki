# 数据层与依赖注入

## 存储方式

项目没有用 Room，按用途分三种：

| 位置 | 方式 | 典型内容 |
|---|---|---|
| `data/prefs/` | DataStore Preferences | 设置（`AppSettings`）、界面形态（`AgentSurface`）、开关 |
| `data/store/` | 文件/JSON 实体存储 | 记忆、任务记录、文档索引 |
| `data/export/` | 导出 | 任务与日志导出 |

选型理由：设置是键值对，用 DataStore 最省事；记忆与任务文档结构会演进，用 JSON 更利于向前兼容；没有复杂联表查询，引入 Room 不划算。

## 关键入口

| 类 | 职责 |
|---|---|
| `AppSettings` | 设置单一来源，`Flow` 暴露，写入即持久化 |
| `AgentSurface` | 界面形态（对话 / 任务 / 编码）持久化 |
| `MemoryStore` | 页面记忆与任务做法 |
| `TaskDocRepository` | 任务文档 |
| `AgentDocRepository` | Agent 文档 |
| `McpStore` | MCP 服务配置 |
| `DocumentEngine` | 文档落盘与预览 |

## 依赖注入（Koin）

装配点：`app/src/main/java/com/phoneagent/di/AppModule.kt`。单例清单（复刻时按此顺序装配）：

```
AppSettings
AiClient.create()
ShizukuManager
MemoryStore
DocumentEngine
AgentDocRepository(get())
TaskDocRepository
MethodDocRetriever
TermuxBridge
TestEngine(get())
SkillRegistry(SkillCatalog.builtins())
McpTransportFactory.managerOf(emptyList())
McpStore
SkillExecutionGateway(get(), get())
ShizukuBootstrap
WirelessAdbPairingFlow(get())
UpdateManager(get())
CodingRuntimeManager
CodingEnvClient
CodingAgentBridge(get(), get(), get())
+ viewModel { ... }
```

规则：

1. 只有真正全局的状态才用 `single`，页面状态放 ViewModel；
2. 构造注入，不用全局静态单例；
3. 跨进程对象（Provider/env 客户端）不要缓存绑定，断线后重建。

## 数据流向

```
UI (Compose) → ViewModel → engine/feature
                           ├→ data/prefs|store（持久化）
                           └→ device/provider|env（跨进程）
```

`domain` 只提供模型与规则，不读写存储。

## 隐私

- 密钥只存 DataStore，不写日志；
- 记忆与任务记录默认只在本机；
- 导出功能需要用户显式触发，不自动上传。
