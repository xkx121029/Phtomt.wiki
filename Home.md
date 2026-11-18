# Happy Phone Agent（Phtomt）

运行在 Android 上的 AI 智能体应用：用一句自然语言描述目标，应用自动规划步骤、观察页面、执行点击 / 滑动 / 输入，并带验证地完成任务。

- 主应用只做决策与编排；无障碍、内置 Shizuku server、Termux 三条能力通道都在独立的 Provider APK 里，经 AIDL 远程驱动。
- 支持三形态路由：手机操控 / 编码委托 / 纯对话。
- 内置编码运行时（Node + ICU + `agent-host`）随 APK 分发，可在设备内执行编码任务。

## 从这里开始

| 页面 | 适合谁 |
|---|---|
| [快速开始](Quick-Start) | 第一次把项目跑起来 |
| [功能总览](Features) | 想知道它能做什么 |
| [配置说明](Configuration) | 模型、动作模式、通道、构建参数在哪配 |
| [构建与发版](Build-and-Release) | 出包、发版、补挂 Gitee 附件 |
| [渠道模型](Channels) | 搞清楚 `main` 与 `nightly` 的差别 |
| [架构说明](Architecture) | 改代码前先了解模块边界 |
| [设备通道](Device-Provider) | 无障碍 / Shizuku / Termux 怎么工作 |
| [编码运行时](Coding-Runtime) | 手机内跑 Node 与环境组件 |
| [开发指南](Development) | 目录约定、静态检查、提交规范 |
| [故障排查](Troubleshooting) | 装包失败、功能缺失、CI 报错 |
| [常见问题](FAQ) | 兼容性、体积、数据与升级 |

## 两条发布渠道

| 分支 | 渠道 | 包类型 | 版本名 |
|---|---|---|---|
| `main` | 稳定（偏旧，挑选用） | beta | `0.2.<buildNumber>-beta` |
| `nightly` | 每日构建 | dev | `0.2.<buildNumber>-dev` |

两条分支都保留，互不替代。运行时闭包（`libnode.so`、三个 `libicu*`、`assets/agent-host/host-stdio.js`）、签名、包名**不允许有差异**，差异只允许出现在版本号、渠道标记与发布配置上。

## 仓库

- 代码：<https://github.com/xkx121029/Phtomt>
- 版本号真值：`version.properties`（`BUILD_NUMBER`）
- 发版细节：[docs/release-pipeline.md](https://github.com/xkx121029/Phtomt/blob/main/docs/release-pipeline.md)
