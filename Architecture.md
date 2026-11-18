# 架构说明

## 一句话

主应用只做**决策与编排**，所有「真正动手」的能力都在独立的 Provider APK 里，通过 AIDL 远程调用。

## 模块划分

| 目录 | 职责 |
|---|---|
| `app/` | Compose UI、依赖注入、页面与导航、应用内日志 |
| `domain/` | 纯 Kotlin：意图、能力规格、计划与步骤模型，不含 Android 依赖 |
| `data/` | 持久化（设置、记忆、任务）、仓库实现 |
| `device/` | `DeviceOpsChannel` 等设备操作客户端，经 AIDL 调 Provider |
| `engine/` | 规划 → 执行 → 观察 → 验证的流水线，端侧意图转译 |
| `feature/` | 面向场景的聚合能力（如短信、编码任务） |
| `coding/` | 设备内编码运行时：PRoot 环境、Node 宿主、会话管理 |
| `provider/` | 三通道实现：无障碍服务、内置 Shizuku server、Termux 命令 |
| `provider-api/` | Provider 与主应用之间的 AIDL 接口定义 |
| `env/` | 面向 `execve` 的辅助包（`targetSdk 28`） |
| `website/` | 下载站（Node/Express + Vue） |
| `tool/` | 构建、发版、Gitee 附件补挂等脚本 |
| `docs/` | 发版链路、项目结构、优化记录等文档 |

依赖方向：`app → feature/engine → domain`，`domain` 不反向依赖任何 Android 模块。

## 三形态路由

一次用户输入先被路由到三种形态之一：

1. **手机操控**：需要点击、滑动、输入、读屏的任务，走 Provider 通道。
2. **编码委托**：需要写脚本、跑命令的任务，走设备内编码运行时。
3. **纯对话**：不需要设备的问答。

路由失败或有歧义时回退到对话，并把「为什么没走另两种」写进日志，便于复盘。

## 运行时闭包

编码能力依赖随包分发的 5 个文件，缺一即不可用：

```
lib/arm64-v8a/libnode.so
lib/arm64-v8a/libicudata.so
lib/arm64-v8a/libicui18n.so
lib/arm64-v8a/libicuuc.so
assets/agent-host/host-stdio.js
```

CI 的 `Assert bundled coding runtime` 直接读取最终 APK 校验这 5 项（见 [构建与发版](Build-and-Release)）。

## Provider 与组件的同步

`provider/`、`provider-api/`、`env/` 的产物不进 Git（`*.apk` 被忽略），由 Gradle 任务在构建前解包进 `app/src/debug|release/assets/`，并用 `config/provider-assets/*.sha256` 记录源码指纹。源码变了而资产没同步，`merge*Assets` 会直接失败——这是刻意的防呆，不是 bug。

## 数据与隐私

- 设置与记忆默认只存本机；模型调用走用户自己配置的接口。
- 应用内日志按天滚动，敏感字段脱敏后再落盘。
