# 渠道模型

项目有两条长期分支，**都保留，互不替代**。

| 分支 | 定位 | 包 | 节奏 |
|---|---|---|---|
| `main` | 稳定渠道 | beta | 从 `nightly` 挑选已验证内容并入 |
| `nightly` | 每日渠道 | dev | 每天出包，改动最全 |

## 允许有的差异

- `version.properties` 里的 `BUILD_NUMBER`（各自计数器，取较大值合并）
- 渠道标记与 `versionName` 后缀（`-beta` / `-dev`）
- 发布配置（Release 命名、是否挂附件等）

## 不允许有的差异

以下三项属于功能完整性，任何渠道缺了都是坏包：

1. **运行时闭包**：`lib/arm64-v8a/libnode.so`、`lib/arm64-v8a/libicu{data,i18n,uc}.so`、`assets/agent-host/host-stdio.js`
2. **签名**：证书 SHA-256 `2b67b91a…3cbeed`
3. **包名**

CI 对两条分支都跑同一组断言（[构建与发版](Build-and-Release) 第 2 节），差异只体现在版本号与渠道标记上。

## 合并规则

- 方向固定：`nightly` → `main`，用 **merge**，不用 rebase、不 squash、不重写已验证提交。
- 冲突原则：**两边行为都保留**；不允许为了让冲突消失而砍掉一侧功能。
- `version.properties` 取较大 `BUILD_NUMBER`；CI 以功能更完整的一版为基线，逐段比对而不是整文件二选一。
- 合并后验证：`git rev-list --left-right --count main...nightly` 的右侧应为 `0`，关键目录 diff 为空，运行时闭包 5 个文件在两条分支都在。

## 用户该装哪个

| 场景 | 建议 |
|---|---|
| 日常使用、要稳定 | `main` 的 beta 包 |
| 想第一时间用新功能 | `nightly` 的 dev 包 |
| 已装了早期缺运行时的包 | 直接升级到 `v0.2.9121-beta` 或更新版本 |

包内版本名带 `-beta` / `-dev` 后缀时，`versionCode` 仍然只按 `BUILD_NUMBER` 递增，跨渠道可覆盖安装（前提是签名一致）。
