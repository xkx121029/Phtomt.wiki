# 配置说明

配置分三层：**构建期**（Gradle 属性）、**运行期**（应用设置）、**机器级**（环境变量）。三者互不覆盖，排查时先确认改动落在哪一层。

## 一、构建期

| 参数 | 作用 | 常用值 |
|---|---|---|
| `-PbuildNumber=NN` | 指定版本号，CI 注入 | 由 CI 计算 |
| `-Pchannel=beta\|dev` | 渠道标记，决定 `versionName` 后缀 | `beta` / `dev` |
| `config/build-modules.properties` | 可选模块开关（Vue / Git / GitHub） | 默认关闭 |

`BUILD_NUMBER` 的唯一真值是仓库根的 `version.properties`，构建产包时自增并回写；只在跑 `assemble` / `bundle` / `build` 时动它。

## 二、运行期（应用内设置）

主要分组：

1. **模型接入**：接口地址、密钥、模型选择；设置页带“连接测试”和“模型列表”探测（`engine/connect/AiTools.kt`）。
2. **动作模式**：决定每一步允许用哪些通道、失败如何降级（`execution/ActionMode`、`ChannelPolicy`、`ChannelLadder`）。
3. **Provider 通道**：无障碍 / Shizuku / Termux 的授权状态与优先级，见 [设备通道](Device-Provider)。
4. **编码环境**：工作区、工具链探测、是否启用编码（`coding/env`）。
5. **界面与浮层**：浮窗形态、边缘光效、任务通知样式。
6. **记忆与规则**：页面记忆、任务做法文档、规则作用域（`engine/context`、`engine/docs`）。

> 具体的开关名称以应用内当前版本为准；本页只描述分组与影响面。

## 三、机器级（发版相关）

| 变量 | 用途 | 设置方式 |
|---|---|---|
| `GITEE_TOKEN` | Gitee 附件补挂脚本读取 | `setx GITEE_TOKEN <token>`，只需一次 |

`GITEE_TOKEN` 只被 `tool/gitee_attach.py` 读取，脚本不落盘、不打印；日志在 `%LOCALAPPDATA%\hpa\gitee-attach.log`。

## 四、密钥与签名的边界

- 签名用的 debug keystore 以 Secret 形式注入 CI，**不进仓库**、不进 Wiki。
- 证书指纹固定为 `2b67b91a…3cbeed`，本机与 CI 必须一致，否则包不能互相覆盖安装。

## 五、改了配置怎么验证

```bash
./gradlew :app:assembleDebug -PbuildNumber=9200 -Pchannel=beta
```

装包后到「关于」确认 `versionName` 为 `0.2.9200-beta`；不一致说明参数没生效，先查 Gradle 缓存与 CI 注入顺序。
