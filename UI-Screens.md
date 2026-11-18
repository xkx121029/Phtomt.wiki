# 页面与导航

## 底部 Tab

定义在 `ui/MainTabs.kt`，默认顺序：

```
home;chat;coding;agent;memory;settings
```

| id | 页面 | 说明 |
|---|---|---|
| `home` | 首页 | 入口与快捷任务 |
| `chat` | 对话 | 纯对话形态；融合形态下可并入 `agent` |
| `coding` | 编码 | 编码工作区与会话 |
| `agent` | 任务 | 任务执行与执行流 |
| `memory` | 记忆 | 页面记忆与做法文档 |
| `settings` | 设置 | 配置中心 |

`home` 与 `settings` 是钉住的，不可隐藏；其余可排序。默认布局常量：

```
DEFAULT = "home;chat;coding;agent;memory;settings"
```

Tab 布局的序列化/反序列化抽成纯函数，便于 JVM 单测 round-trip。

## 页面目录（`ui/`）

| 目录 | 页面/内容 |
|---|---|
| `home/` | 首页 |
| `chat/` | 对话 |
| `agent/` | 任务与执行流 |
| `coding/` | 编码工作区 |
| `memory/` | 记忆 |
| `settings/` | 设置（Home / Visual / Components / QuickPanel 拆分） |
| `model/` | 模型配置 |
| `browser/` | 浏览器页 |
| `skill/` | 技能管理 |
| `onboarding/` | 首次引导 |
| `voice/` | 语音入口（含 `VoiceDemoActivity`） |
| `workbench/` | 工作台 |
| `debug/` | 调试页（执行流、日志） |
| `test/` | 场景测试页 |
| `components/` | 复用组件 |
| `theme/` | 四条主题轴与令牌 |
| `icons/` | 图标（Lucide） |

## 独立 Activity

| Activity | 用途 |
|---|---|
| `MainActivity` | 唯一主入口，承接桌面启动、深链、分享、划词 |
| `EditorActivity` | 编码编辑器 |
| `PreviewActivity` | 产物预览 |
| `VoiceDemoActivity` | 语音交互演示 |

## 导航约定

1. 页面只通过状态驱动，不用命令式跳转堆栈；
2. 入口参数（分享文本、深链）在 `MainActivity` 归一后交给 `IntentRouter`；
3. 浮层与页面共享 `AgentStatusStore`，不各自维护任务状态；
4. 页面不直接调用 AIDL，统一走 `device/provider` 与 `coding/*` 的封装。

## 复刻检查

- 底部 Tab 顺序与默认布局常量一致；
- `home`/`settings` 不可被隐藏；
- 分享进来的文本不会丢掉多段内容（`SEND_MULTIPLE`）；
- 深链能直接进入任务页并带上参数。
