# 复刻路线

目标：只凭本 Wiki 与仓库现有代码，从零搭出一个可构建、可发版、行为一致的副本。按下面八步走，每一步都有可验证的产出。

## 0. 先决条件

| 项 | 值 |
|---|---|
| JDK | 17（CI 用 21 构建，模块 compileOptions 为 17） |
| Gradle | 8.14.4（用仓库 Wrapper） |
| AGP / Kotlin | 8.13.2 / 2.4.20 |
| Android SDK | compileSdk 36、targetSdk 36、minSdk 26 |
| NDK / CMake | CMake 3.22.1（`app/src/main/cpp`） |
| 设备 | arm64-v8a 真机（x86_64 仅为 UI 核对旁路） |

依赖仓库已在 `settings.gradle.kts` 里指向阿里云镜像优先，国内网络可直接构建。

## 1. 骨架

`settings.gradle.kts` 共 14 个模块：`:app`、`:provider`、`:provider-api`、`:env`、`:env-api`，以及 9 个 Shizuku 本地源码模块（`:shizuku-aidl`、`:shizuku-shared`、`:shizuku-api`、`:shizuku-provider`、`:shizuku-common`、`:shizuku-starter`、`:shizuku-server-shared`、`:shizuku-rish`、`:shizuku-server`）。

复刻要点：Shizuku 不是 Maven 依赖，而是 vendor 进 `third_party/shizuku/`，且各模块需显式声明 compileSdk/minSdk（upstream 靠自己的 settings 注入，这里不存在）。详见 [模块与目录](Module-Layout)。

## 2. 版本号与构建参数

版本号必须在 **root** 统一计算，子模块只读取 `rootProject.extra["buildNumber"]`，否则并行配置下 `:app` 与 `:provider` 会算出不同值。算法见 [构建参考](Build-Reference)。

## 3. 跨进程契约

先写 `provider-api` 与 `env-api` 的 AIDL，再写两边实现。契约不一致会导致运行时 `BadParcelableException`，且很难从堆栈看出根因。方法清单见 [运行时契约](Runtime-Contracts)。

## 4. 主应用分层

按 `domain ← engine ← app` 的方向组织，`domain` 不依赖 Android。完整包树见 [模块与目录](Module-Layout)。

## 5. 运行时闭包

复刻最容易漏的一步：把 Node 与 ICU 按 Android so 命名规范放进 `app/src/main/jniLibs/arm64-v8a/`，并把 `agent-host` 生成到 `app/src/main/assets/agent-host/`。清单与生成脚本见 [资产与工具链](Assets-and-Toolchain)。

## 6. CI 与断言

复刻“能发版”的关键是三件事：固定签名、运行时闭包断言、版本名与 tag 一致性。步骤见 [CI 流水线](CI-Pipeline)。

## 7. 验证

1. `./gradlew :app:assembleDebug` 通过；
2. `unzip -l` 能看到 5 个运行时文件；
3. `apksigner verify --print-certs` 指纹为 `2b67b91a…3cbeed`；
4. 装上后三形态各跑一条任务。

## 8. 发布

打 tag → CI 出包 → GitHub artifact → Gitee 补挂。见 [构建与发版](Build-and-Release)。

## 复刻时最容易做错的五件事

1. 在子模块各自算版本号；
2. 用 Maven 上的 Shizuku 依赖替代 vendor 源码，导致 server 拉不起来；
3. `jniLibs` 用了压缩打包（`useLegacyPackaging=false`），运行时无法执行 so；
4. 只还原 keystore 文件、没有显式 `signingConfig`，AGP 临时生成随机签名；
5. 改了 `provider/` 忘了 `syncProviderAssets`，构建因指纹不一致失败。
