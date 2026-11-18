# CI 流水线

工作流：`.github/workflows/android-ci.yml`（名为 `Android CI`）。

## 触发

- push 到 `main` / `nightly`
- pull request
- `workflow_dispatch` 手动触发

## 环境与密钥

| 项 | 值 |
|---|---|
| JDK | 21（构建工具链；模块编译目标仍为 17） |
| Gradle 缓存 | `gradle/actions/setup-gradle@v4` |
| `DEBUG_KEYSTORE_B64` | 固定 debug keystore 的 base64 |
| `DEBUG_KEYSTORE_PASS` | keystore 密码 |
| `GITHUB_TOKEN` | 发布 Release、持久化版本号 |
| `GITEE_TOKEN` | 发布 Gitee Release |

`DEBUG_KEYSTORE_B64` 还原后通过环境变量 `HPA_DEBUG_KEYSTORE` 传给 Gradle，见 [构建参考](Build-Reference) 的签名段。

## 步骤（按顺序）

1. **Checkout**（`actions/checkout@v5`）
2. **Set up JDK 21**（`actions/setup-java@v4`）
3. **Set up Gradle cache**
4. **Grant execute permission for gradlew**
5. **Restore fixed debug keystore**
6. **Detekt + Lint**（静态分析，非阻断）
7. **Detekt baseline guards**（基线只减不增）
8. **Unit tests + coverage gates**
9. **Compute version + tag**
10. **Sync assets + assemble Debug APK**
11. **Rename APK**
12. **Assert APK version matches tag** —— 包内 `versionName` 必须为 `0.2.<n>` 或 `0.2.<n>-<channel>`
13. **Verify APK signature** —— `apksigner` 读最终 APK 的证书指纹，必须等于 `2b67b91a…3cbeed`
14. **Assert bundled coding runtime** —— `unzip -l` 检查 5 个运行时文件
15. **Upload APK artifact**（`actions/upload-artifact@v4`）
16. **Upload reports**（覆盖率与静态检查报告）
17. **Publish GitHub Release**
18. **Persist version counter**（回写 `version.properties` 到仓库）
19. **Publish Gitee Release**

顺序很关键：**先 GitHub Release，再持久化版本号，最后 Gitee Release**。版本号持久化必须在出包成功之后，否则失败构建也会推进版本；Gitee 放最后，避免其网络抖动阻断主链路。

## 三道硬断言

| 断言 | 失败原因 | 修复方向 |
|---|---|---|
| 版本名与 tag 一致 | `-PbuildNumber` / `-Pchannel` 没传对 | 检查步骤 9/10 的传参 |
| 签名指纹 | keystore 未还原或未显式启用 | 检查 5 与 Gradle 的 `signingConfig` |
| 运行时闭包 | jniLibs 被忽略或未同步 | 检查 `.gitignore` 豁免与资产步骤 |

这三条在 `main` 与 `nightly` 都必须存在——运行时闭包属于功能完整性，不是渠道差异。

## 产物

- APK：Actions artifact，名称由版本步骤输出（`steps.ver.outputs.apk`）。
- 报告：`reports-<run_number>`。
- 取包走 API：`api.github.com/repos/xkx121029/Phtomt/actions/artifacts/<id>/zip`，不要用 Release 直链。

## 复刻要点

1. Secrets 必须齐全，否则签名步骤会生成随机 keystore；
2. 版本步骤要能写入 tag，且 tag 与包内版本一致；
3. 上传 artifact 后再发布 Release，避免 Release 指向不存在的资产；
4. 任何断言失败都应让流水线变红，不要加 `continue-on-error`。
