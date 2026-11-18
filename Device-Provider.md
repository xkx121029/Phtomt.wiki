# 设备通道（Provider）

所有“真正动手”的能力都在独立的 Provider APK 里。主应用不直接持有无障碍权限，也不需要用户单独安装 Shizuku。

## 三条通道

| 通道 | 实现 | 适用 |
|---|---|---|
| 无障碍 | `AgentAccessibilityService` + `ActionExecutor` | 读屏、点击、滑动、输入 |
| 内置 Shizuku server | `shell/ShizukuManager`、`ShizukuBootstrap` | 需要 shell 级操作时 |
| Termux | `TermuxBridge` | 已装 Termux 且授权时 |

`ChannelLadder` 决定优先级与回退顺序：一条通道失败自动尝试下一条，最终失败才向用户报错。

## 跨进程契约

- 接口定义在 `provider-api/`：`IDeviceProvider`（AIDL）+ 共用 Parcelable。
- 主应用侧客户端：`device/provider/ProviderManager`，负责安装引导、版本比对、AIDL 绑定与自检。
- 连接失败时先看 `ProviderManager` 的自检结果，再看通道日志。

## 版本匹配

主应用与 Provider 的 `versionCode` 需要匹配（同一次构建产出）。不匹配时主应用会提示更新 Provider，而不是静默降级——静默降级会让用户以为功能坏了。

## 资产同步（本地开发最容易踩）

`provider/`、`provider-api/`、`env/` 的产物不进 Git（`*.apk` 被全局忽略），构建前由 Gradle 解包进 `app/src/debug|release/assets/`，并用 `config/provider-assets/*.sha256` 记录源码指纹：

```bash
./gradlew :app:syncProviderAssets
```

源码变了而资产没同步，`merge*Assets` 会直接失败。这是刻意的防呆。

## 排障顺序

1. 设置里看 Provider 是否已安装、版本是否与主应用一致；
2. 三条通道至少一条有权限；
3. 重装 Provider 后重启主应用；
4. 仍失败再看日志与自检项。
