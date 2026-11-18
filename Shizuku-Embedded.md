# Shizuku 内嵌链路

项目**不要求用户安装官方 Shizuku**。Shizuku 的客户端与 server 源码被 vendor 进仓库，server 类打进 Provider APK，由 shell 身份经 `app_process` 拉起。

## 1. vendor 的模块

`third_party/shizuku/` 下 9 个模块（`settings.gradle.kts` 显式 include）：`aidl`、`shared`、`api`、`provider`、`common`、`starter`、`server-shared`、`rish`、`server`。

这些模块不是 Maven 依赖。若换成 Maven 版 Shizuku，`server` 不一定在 classpath 里，拉起会失败——这是复刻时最容易走偏的一步。

本地化改动：

- 各模块显式声明 compileSdk/minSdk（upstream 依赖自己的 settings 注入，这里没有）；
- `rish` 裁掉了原生 so，只保留 Java 层；
- `server` 与 `provider` 的 consumer proguard 规则保留 `rikka.shizuku.server.ShizukuService` 等入口类。

## 2. 启动命令（`provider/src/main/java/com/phoneagent/provider/shell/AdbWirelessTransport.kt:129-152`）

```sh
pkill -f rikka.shizuku.server.ShizukuService
CLASSPATH=<apk> nohup app_process -Djava.class.path=<apk> /system/bin \
  --nice-name=shizuku_server_<pkg> rikka.shizuku.server.ShizukuService \
  >/dev/null 2>&1 &
```

要点：

| 细节 | 原因 |
|---|---|
| `pm path <pkg> \| head -n1 \| cut -d: -f2-` 取 APK 路径 | `pm path` 输出带 `package:` 前缀；用 `tr -d` 会误删路径里的冒号 |
| `CLASSPATH` 与 `-Djava.class.path` 都设为 APK | server 类就在这个 APK 里 |
| `--nice-name=shizuku_server_<pkg>` | 与官方 Shizuku 进程区分，避免 `pkill` 误杀/冲突 |
| `nohup … &` + 输出重定向 | shell 会话断开后 server 继续存活 |
| 启动前先 `pkill` | 清理旧实例与官方残留；无匹配时非零退出码属预期 |

启动命令本身无输出，**就绪与否由 binder 轮询确认**，不能靠命令返回码判断。

## 3. 就绪判定（`device/shell/ShizukuBootstrap.kt`）

| 常量 | 值 | 作用 |
|---|---|---|
| `STATUS_POLL_MS` | 3 000 ms | 轮询间隔 |
| `STATUS_TIMEOUT_MS` | 2 500 ms | 单次状态读取超时 |
| `READY_TIMEOUT_MS` | 30 000 ms | 等待 server 就绪总上限 |
| `PAIR_TIMEOUT_MS` | 90 000 ms | 无线调试配对上限 |
| `SHELL_TIMEOUT_MS` | 35 000 ms | shell 执行（Provider 内 30s 强杀） |

流程：`refreshStatus()` → `ensureReady()` → 未就绪则 `pairAndEnsureReady(code)`（引导无线调试配对）→ 成功后 `executeShell()` 复用命令通道。

## 4. 无线调试会话

`AdbWirelessTransport` 负责：mDNS 发现、配对、建立 shell 会话、拉起 server、执行命令、关闭。会话断开时 `shutdown()` 置 `connectedNow=false`，上层重新走 `ensureReady`。

## 5. 权限与边界

- Provider 声明 `com.phoneagent.permission.BIND_PROVIDER`，主应用必须持有同名权限才能绑定（否则 `SecurityException`）。
- server 进程以 shell uid 运行，能力边界等同 `adb shell`，**不是 root**。
- Termux 通道是普通应用权限，不能执行 `input` / `am` 等系统命令，因此 `ChannelPolicy` 的指针、按键、启动类候选里刻意不含 Termux。
- 拉起失败时按 `ChannelLadder` 退回：内置 Shizuku → 无线调试会话 → 无障碍 / 本应用直启。

## 6. rish

`third_party/shizuku/manager/src/main/assets/rish` 是脚本入口，最终执行：

```sh
/system/bin/app_process -Djava.class.path="$DEX" /system/bin \
  --nice-name=rish rikka.shizuku.shell.ShizukuShellLoader "$@"
```

复刻时若不需要 rish，可保留资产但不在 UI 暴露；不要删 `server` 模块。

## 7. 复刻验收

1. 安装 Provider → 授权无线调试 → `ensureReady()` 返回成功；
2. `adb shell ps -A | grep shizuku_server` 能看到 `shizuku_server_com.phoneagent.provider`；
3. 主应用绑定成功，`shizukuState()` 为可用；
4. 关闭 Provider 后主应用能降级到无障碍而不是崩溃。
