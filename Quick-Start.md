# 快速开始

## 环境要求

| 项 | 版本 |
|---|---|
| JDK | 17（CI 口径） |
| Android SDK | compileSdk / targetSdk 36，minSdk 26 |
| Gradle | 用仓库自带 Wrapper（8.14.x），不要用系统 Gradle |

## 克隆与首次同步

```bash
git clone https://github.com/xkx121029/Phtomt.git
cd Phtomt
```

**首次克隆必须同步组件资产**，否则装到手机上通道全不可用（`assets/` 下只有 `version.txt`，APK 被 `*.apk` 全局忽略）：

```bash
./gradlew :app:syncProviderAssets :app:syncEnvAssets
```

改了 `provider/`、`provider-api/` 之后也要重跑 `:app:syncProviderAssets`——不跑的话 `mergeDebugAssets` / `mergeReleaseAssets` 会因为源码指纹（`config/provider-assets/*.sha256`）对不上而**直接构建失败**。

## 构建

```bash
./gradlew :app:assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

安装到设备：

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 版本号怎么来的

- `versionCode = buildNumber`，`versionName = 0.2.<buildNumber>`；传 `-Pchannel=beta|dev` 时追加 `-beta` / `-dev`。
- 取值优先级：`-PbuildNumber=NN`（CI 注入）> `version.properties` > git 提交数。
- 只有真正产出 APK 的任务（`assemble` / `bundle` / `build`）才自增并回写 `version.properties`；跑单测、detekt 不吃版本号。
- 版本号只增不减，避免 `versionCode` 回退导致覆盖安装失败。

## 常用检查

```bash
./gradlew :app:testDebugUnitTest      # 单元测试
./gradlew :app:detekt                 # 静态检查（基线只减不增）
./gradlew :app:lintDebug              # Lint
```

## 下一步

- 想理解渠道差异 → [渠道模型](Channels)
- 想出包发版 → [构建与发版](Build-and-Release)
- 构建报错 → [故障排查](Troubleshooting)
