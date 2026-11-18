# 资产与工具链

## 随包资产（`app/src/main/assets/`）

| 目录 | 内容 |
|---|---|
| `agent-host/` | Node 宿主：`host-stdio.js` 及 `providers/`、`tools/` 等零依赖 ESM 源码，由 `tool/bundle_host.mjs` 从 happy_ACA 仓库同步 |
| `skills/` | 随包技能（每个技能一个目录，含 `skill.json` 与 `prompt.md`），如 `happyac-coding` |
| `editor/` | 编码编辑器前端资源 |

`agent-host/` 与 `env/`、`provider/` 的构建产物属于**生成物**，`.gitignore` 有对应规则；但 `host-stdio.js` 必须入库（CI 与打包都直接读它）。

## 原生库（`app/src/main/jniLibs/arm64-v8a/`）

| 文件 | 约 |
|---|---|
| `libnode.so` | 44.1 MB |
| `libicudata.so` | 31.6 MB |
| `libicui18n.so` | 3.2 MB |
| `libicuuc.so` | 1.9 MB |
| `libllama.so` | 41.7 MB |
| `libmtmd.so` | 18.3 MB |
| `libggml.so` / `libggml-base.so` / `libggml-cpu.so` | 1.7 / 8.1 / 4.5 MB |
| `libcrypto.so` / `libssl.so` / `libcares.so` | 5.0 / 0.8 / 0.3 MB |
| `libsqlite3.54.1.so` | 1.2 MB |
| `libc++_shared.so` / `libz.so` | 1.4 / 0.1 MB |

两类用途：Node 运行时（node/icu/ssl/crypto/cares/z/sqlite）与端侧视觉（llama/mtmd/ggml）。CI 只断言前者中的 5 个文件。

## 生成工具（`tool/`）

| 文件 | 作用 |
|---|---|
| `bundle_host.mjs` | 把 happy_ACA 的 ESM 源码同步到 `assets/agent-host/` |
| `bundle_runtime.py` | 从 Termux 打包 Node 及依赖，按 Android `lib*.so` 规范输出到 `jniLibs/<abi>/` |
| `build_icu_small.sh` / `copy_small_icu.py` | ICU 裁剪实验（结论：暂不合并） |
| `icu4c-src.tgz` / `icu_tags.json` | ICU 源码与标签，供裁剪脚本使用 |
| `gitee_attach.py` | 把 CI 产物补挂到 Gitee Release（幂等，计划任务调用） |
| `hpa_log_receiver.py` | 本机接收设备 debug 日志（`127.0.0.1:19090`，写 JSONL） |
| `verify_brand_mark.py` | 校验品牌标识资源 |

## 生成与提交的边界

| 内容 | 是否入库 |
|---|---|
| `agent-host/host-stdio.js` | **是** |
| `jniLibs/arm64-v8a/*.so` | **是**（全局 `*.so` 忽略后有 `!app/src/main/jniLibs/**/*.so` 豁免） |
| `app/src/{debug,release}/assets/provider|env/` | 否（构建前同步） |
| `app/build/`、`version.properties` 的构建期改动 | 否 / 说明见下 |

`version.properties` 本身入库，但构建会回写 `BUILD_NUMBER`，所以工作区常显示为脏；这是预期行为，不需要提交，除非你要固定版本号。

## 复刻顺序

1. `bundle_runtime.py` 产出 so → 放进 `jniLibs`；
2. `bundle_host.mjs` 产出 `host-stdio.js` → 放进 `assets/agent-host`；
3. 构建 `:provider` 与 `:env`，跑 `:app:syncProviderAssets` / `:app:syncEnvAssets`；
4. `assembleDebug` 后 `unzip -l` 核对 5 个运行时文件。

## 校验命令

```bash
unzip -l app/build/outputs/apk/debug/app-debug.apk | grep -E "libnode\.so|libicu|host-stdio\.js"
```

5 行齐全才算通过。
