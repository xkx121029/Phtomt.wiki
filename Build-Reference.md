# 构建参考

## 工具链（`gradle/libs.versions.toml`）

| 组件 | 版本 |
|---|---|
| Gradle | 8.14.4 |
| AGP | 8.13.2 |
| Kotlin | 2.4.20 |
| Compose BOM | 2026.06.01（ui 1.11.4 / material3 1.4.0） |
| Koin | 4.0.0 |
| OkHttp | 4.12.0 |
| DataStore | 1.1.1 |
| kotlinx-serialization | 1.7.3 |
| Coroutines | 1.9.0 |
| Haze（毛玻璃） | 1.4.0 |
| Lucide 图标 | 1.1.0 |
| ML Kit 中文 OCR | 16.0.1 / common 18.11.0 |
| detekt | 1.23.8 |

Compose BOM 刻意不取最新：更新那批要求 AGP 9.1+ 与 compileSdk 37，会把“换版本”变成“换构建系统”。

## 版本号算法（root `build.gradle.kts`）

```
stored  = version.properties 的 BUILD_NUMBER（缺失为 0）
gitBase = git rev-list --count HEAD
base    = max(stored, gitBase, 0)
注入    = -PbuildNumber=NN
value   = 注入 ?: (产出APK的构建 ? base+1 : max(base,1))
buildNumber = max(value, 1)
```

- “产出 APK 的构建”指任务名含 `assemble` / `bundle` / `build` / `androidpackage`。
- **回写发生在 packaging 任务成功之后**，失败构建与 `--dry-run` 不吃版本号。
- 子模块只读 `rootProject.extra["buildNumber"]`；`versionCode = buildNumber`，`versionName = 0.2.<buildNumber>`。
- 渠道后缀（`-beta` / `-dev`）由发布侧拼接，`app/build.gradle.kts` 本身只产出 `0.2.<n>`。

## 签名

两套并存：

1. **正式签名**：`app/upload-signing.properties`（本地文件，不入库）存在时创建 `release` 签名配置。
2. **CI 固定 debug 签名**：环境变量 `HPA_DEBUG_KEYSTORE` 指向还原后的 keystore 时，`maybeCreate("debug")` 显式覆盖，密码取 `HPA_DEBUG_KEYSTORE_PASS`（默认 `android`），别名 `androiddebugkey`。

必须显式指定，不能依赖 AGP 对 `~/.android` 的推断——推断失败会临时生成随机 keystore，导致 CI 包与本机包不能互相覆盖安装。证书指纹固定 `2b67b91a…3cbeed`。

## 打包

| 配置 | 值 |
|---|---|
| `namespace` / `applicationId` | `com.phoneagent` |
| compileSdk / minSdk / targetSdk | 36 / 26 / 36 |
| ABI | 默认仅 `arm64-v8a`；`-PincludeX86_64=true` 时追加（不含端侧 so） |
| `jniLibs.useLegacyPackaging` | **true**（so 必须是真实文件，Android 10+ 才能执行） |
| `buildFeatures` | compose、buildConfig、aidl 全开 |
| release | `minifyEnabled` + `shrinkResources`，`proguard-android-optimize.txt` |
| debug | 不开混淆，开单元测试覆盖率 |
| Java/Kotlin | 17 |

## 自定义任务与防呆

| 任务 | 作用 |
|---|---|
| `:app:syncProviderAssets` | 把 provider 产物解包进 `assets/provider/` 并写 `config/provider-assets/*.sha256` |
| `:app:syncEnvAssets` | 同上，针对 `assets/env/` |
| detekt 基线守卫 | `config/detekt/`，只减不增 |

源码指纹与资产不一致时，`merge*Assets` 会直接失败——这是刻意设计。

## 构建锁

root 里实现了“单构建槽位”的构建锁，因为同一工作区常有多条线并行跑 Gradle，实测会互相踩：kotlin-classes 删除冲突、daemon 被杀、`bundle_host.mjs` 重写 assets 时被 `mergeAssets` 占用导致 Windows `EPERM`。

## 本地命令

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:detekt
./gradlew :app:syncProviderAssets :app:syncEnvAssets
```
