# 构建与发版

只讲一件事：**一次发版从提交到用户能下载，中间发生了什么。**

## 1. 谁触发、出什么包

| 触发 | 分支 | 渠道 | tag 形态 |
|---|---|---|---|
| 推送 / 打 tag | `main` | beta | `v0.2.<n>-beta` |
| 推送 / 打 tag | `nightly` | dev | `v0.2.<n>-dev` |

- 出的是 **debug 变体 + 固定 debug keystore**（GitHub Secrets 里的 `DEBUG_KEYSTORE_B64`），证书 SHA-256 为 `2b67b91a…3cbeed`，与本机 `hpa-publish` 产出的包同签名，可以互相覆盖安装。
- 版本号来自 `-PbuildNumber`（CI 注入），产物 `versionCode = buildNumber`，`versionName = 0.2.<buildNumber>-<channel>`。

## 2. 出包前的两道硬断言

任何一道不过，CI 直接失败，不会产出可下载的包。

1. **`Verify APK signature`** —— 用 `apksigner` 校验**最终 APK** 的证书指纹必须等于 `2b67b91a…3cbeed`。
   只检查「keystore 文件被还原」不够：历史上出现过还原成功但 AGP 没用它、三次构建指纹各不相同的情况。
2. **`Assert bundled coding runtime`** —— 用 `unzip -l` 检查最终 APK 必须含：
   - `lib/arm64-v8a/libnode.so`
   - `lib/arm64-v8a/libicudata.so`、`libicui18n.so`、`libicuuc.so`
   - `assets/agent-host/host-stdio.js`

   缺任何一个即失败。这条断言在 `main` 与 `nightly` **两条分支都必须有**——运行时闭包属于功能完整性，不是渠道差异。

另有一条版本断言：包内 `versionName` 必须等于 `0.2.<buildNumber>` 或 `0.2.<buildNumber>-<channel>`，其余一律判红。

## 3. GitHub 侧

- 包是 **Actions artifact**，不是 Release 直链。
- 取包请走 API：`api.github.com/repos/xkx121029/Phtomt/actions/artifacts/<id>/zip`。
- Release 只做记录与说明，附件按需挂。

## 4. Gitee 附件补挂（自动）

Gitee 的发布附件由本机 Windows 计划任务补挂，每 30 分钟跑一次：

- 任务名：`HPA-GiteeAttach`
- 脚本：`tool/gitee_attach.py`
- 令牌：只读环境变量 `GITEE_TOKEN`（`setx` 设置一次）
- 日志：`%LOCALAPPDATA%\hpa\gitee-attach.log`
- 退出码：`0` 成功 / `2` 缺令牌 / `3` 无可补 / `4` 网络失败 / `5` 上传失败

新设置的 `GITEE_TOKEN` 对已登录会话里启动的计划任务可能暂不可见：第一轮常以退出码 2 跳过，5 分钟后的自动重试即读到并成功，无需重启。

## 5. 发版后核对

1. `git ls-remote --tags` 确认 tag 指向当前 head 对应的提交。
2. 下载一次 APK，确认体积正常（含运行时约 70 MB 量级，缺运行时约 34 MB——后者即为坏包）。
3. 用 `unzip -l` 抽查运行时闭包 5 个文件。

详细排查见 [故障排查](Troubleshooting)。
