# 编码运行时

编码能力不是“调个接口”，而是**在手机上真跑一个 Node 宿主 + Linux 用户态环境**。这一页讲清它由什么组成、怎么校验、坏了怎么修。

## 组成

| 组件 | 位置 | 作用 |
|---|---|---|
| Node 动态库 | `app/src/main/jniLibs/arm64-v8a/libnode.so` | Node 运行时本体 |
| ICU 数据与库 | `libicudata.so`、`libicui18n.so`、`libicuuc.so` | 国际化与字符处理，Node 依赖 |
| 宿主脚本 | `app/src/main/assets/agent-host/host-stdio.js` | 与主应用通过 stdio 通信的执行体，由 `tool/bundle_host.mjs` 生成，**必须入库** |
| 编码环境 APK | `env/` | `targetSdk 28`，PRoot + Alpine + 工具链，提供 `execve` 能力 |
| 契约 | `env-api/` | `IEnvProvider` / `IEnvCallback` |

主应用侧入口：`coding/CodingAgentService`、`CodingRuntimeManager`、`coding/agent/*`、`coding/device/HostBridgeServer`。

## 为什么要单独一个 env 组件

Android 10 起对应用内 `execve` 有严格限制。把执行环境放在 `targetSdk 28` 的独立 APK 里，由主应用跨进程调用，是绕开限制同时保持主应用新 targetSdk 的做法。因此 env 组件缺失时，编码功能整体不可用，不是“部分降级”。

## 校验

CI 直接读最终 APK 断言 5 个文件齐全（`Assert bundled coding runtime`）。本地可以这样查：

```bash
unzip -l app/build/outputs/apk/debug/app-debug.apk | grep -E "libnode\.so|libicu|host-stdio\.js"
```

5 行都要有。

## 常见故障

| 现象 | 原因 | 处理 |
|---|---|---|
| 编码页打不开 / 一直转圈 | env 组件未安装或版本不匹配 | 重装同版本 env，重启主应用 |
| Node 启动即崩 | 缺 `libicu*` 或 ABI 不匹配 | 确认 `arm64-v8a` 四个 so 都在 |
| 宿主无响应 | `host-stdio.js` 过期 | `node tool/bundle_host.mjs` 重新生成并提交 |
| 命令找不到 | PRoot 内工具链未解包 | 重新初始化编码环境 |

## 体积与裁剪

完整运行时使包体增加约 37 MB。ICU 曾尝试裁剪，结论是**暂不合并**：裁剪后收益有限且带来兼容风险，需重新评估。构建脚本见 `tool/build_icu_small.sh`、`tool/copy_small_icu.py`。
