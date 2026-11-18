# 故障排查

## 1. 装上了但「编码」功能不可用

先看包体积，这是最快的判据：

| 包 | 体积 | ZIP 条目数 | 运行时闭包 |
|---|---|---|---|
| 正常包（如 `v0.2.9121-beta`） | 约 71 MB | 636 | 5 个文件齐全 |
| 坏包（缺运行时） | 约 34 MB | 581 | 5 个文件全缺 |

已确认的坏包版本：`v0.2.9109-beta`、`v0.2.9110-beta`、`v0.2.9113-beta`、`v0.2.9114-beta`、`v0.2.9116-beta`。

**处理**：升级到 `v0.2.9121-beta` 或更新版本。

自己核对可以这么做：

```bash
unzip -l HappyAgent-<版本>.apk | grep -E "libnode\.so|libicu|host-stdio\.js"
```

没有输出就是坏包。

## 2. 构建失败：provider 资产指纹不一致

现象：`mergeDebugAssets` / `mergeReleaseAssets` 报指纹不匹配。

原因：改了 `provider/`、`provider-api/`、`env/` 但没同步资产。

```bash
./gradlew :app:syncProviderAssets
```

## 3. 构建失败：资产目录里只有 version.txt

首次克隆没跑同步任务，`*.apk` 被全局忽略导致资产为空。同样跑一次 `:app:syncProviderAssets :app:syncEnvAssets`。

## 4. CI 报 `Verify APK signature` 失败

含义：最终 APK 的证书指纹不等于 `2b67b91a…3cbeed`。

检查顺序：
1. Secrets 里的 `DEBUG_KEYSTORE_B64` 是否被改动或过期；
2. 构建里是否真的启用了 `signingConfigs.debug`（只看 keystore 文件存在不算数）；
3. 本地用 `apksigner verify --print-certs` 对同一 APK 复核。

## 5. CI 报 `Assert bundled coding runtime` 失败

APK 里缺 `libnode.so`、`libicu*` 或 `host-stdio.js`。多半是 `jniLibs` 被 `.gitignore` 的全局 `*.so` 规则误伤——确认仓库根 `.gitignore` 里保留了豁免：

```
!app/src/main/jniLibs/**/*.so
```

## 6. CI 报 `versionName 与 tag 不一致`

包内 `versionName` 必须是 `0.2.<buildNumber>` 或 `0.2.<buildNumber>-<channel>` 之一。带渠道后缀属于正常形态；其他任何形态都说明 `-PbuildNumber` / `-Pchannel` 没传对。

## 7. Gitee 附件没挂上

查看 `%LOCALAPPDATA%\hpa\gitee-attach.log`，对照退出码：

| 退出码 | 含义 | 处置 |
|---|---|---|
| 0 | 成功 | — |
| 2 | 缺 `GITEE_TOKEN` | `setx GITEE_TOKEN <token>`，等下一轮（约 30 分钟） |
| 3 | 没有需要补挂的 | 正常 |
| 4 | 网络失败 | 等下一轮；连续多轮失败再查代理 |
| 5 | 上传失败 | 看日志里的响应体，多为 token 权限或附件超限 |

## 8. 设备上通道全不可用

1. 设置里看 Provider 是否已安装、版本是否与主应用匹配；
2. 无障碍 / Shizuku / Termux 三条通道至少一条要授权；
3. 重新执行 `adb install -r` 安装最新 Provider 后，主应用需重启一次。
