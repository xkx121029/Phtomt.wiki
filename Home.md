# Happy Phone Agent（Phtomt）

运行在 Android 上的 AI 智能体应用：用一句自然语言描述目标，应用自动规划步骤、观察页面、执行点击 / 滑动 / 输入，并带验证地完成任务。

- 主应用只做决策与编排；无障碍、内置 Shizuku server、Termux 三条能力通道都在独立的 Provider APK 里，经 AIDL 远程驱动。
- 支持三形态路由：手机操控 / 编码委托 / 纯对话。
- 内置编码运行时（Node + ICU + `agent-host`）随 APK 分发，可在设备内执行编码任务。

## 入门

| 页面 | 内容 |
|---|---|
| [快速开始](Quick-Start) | 环境、首次同步、构建、安装 |
| [功能总览](Features) | 三形态、设备操作域、扩展能力 |
| [常见问题](FAQ) | 兼容性、体积、渠道、升级 |
| [术语表](Glossary) | 全站术语对照 |

## 复刻手册（照着做能重搭）

| 页面 | 内容 |
|---|---|
| [复刻路线](Reproduction-Guide) | 八步流程与五个常见错误 |
| [模块与目录](Module-Layout) | 14 个模块、包树、依赖方向 |
| [构建参考](Build-Reference) | 工具链版本、版本号算法、签名、打包 |
| [运行时契约](Runtime-Contracts) | AIDL 方法、权限、Manifest 组件 |
| [资产与工具链](Assets-and-Toolchain) | assets、jniLibs 清单、生成脚本 |
| [CI 流水线](CI-Pipeline) | 19 个步骤、secrets、三道断言 |
| [引擎行为参数](Engine-Behavior-Params) | 超时、次数上限、熔断阈值（带文件行号） |
| [Shizuku 内嵌链路](Shizuku-Embedded) | vendor 模块、拉起命令、就绪判定 |
| [代码导读](Code-Map) | 逐包逐文件“读它为了知道什么” |
| [数据与依赖注入](Data-and-DI) | 存储选型、Koin 单例 |
| [页面与导航](UI-Screens) | Tab、页面目录、Activity |

## 使用与配置

| 页面 | 内容 |
|---|---|
| [配置说明](Configuration) | 构建期参数、运行期设置、机器级变量 |
| [设备通道](Device-Provider) | 无障碍 / Shizuku / Termux 与 AIDL 契约 |
| [编码运行时](Coding-Runtime) | Node、ICU、env 组件与校验 |
| [技能与 MCP](Skills-and-MCP) | 两种扩展方式与执行网关 |
| [浏览器通道](Browser) | 无头浏览、白名单与约束 |
| [数字助理与通知](Assistant-and-Notifications) | 助理入口、通知索引、降级提示 |
| [虚拟副屏](Virtual-Display) | overlay display 的设计与边界 |
| [界面与主题](UI-Theme-Overlay) | 浮层服务、四条主题轴、动效约束 |

## 原理

| 页面 | 内容 |
|---|---|
| [架构说明](Architecture) | 模块职责与依赖方向 |
| [任务流水线](Task-Pipeline) | 七段流程与观测点 |
| [提示词体系](Prompts) | 编目、正文、装配三层 |
| [安全与隐私](Security-and-Privacy) | 数据边界、权限、外部输入 |

## 构建与发布

| 页面 | 内容 |
|---|---|
| [构建与发版](Build-and-Release) | 触发关系、两道硬断言、Gitee 补挂 |
| [渠道模型](Channels) | main=beta / nightly=dev 与合并规则 |
| [可选构建模块](Build-Modules) | 模块开关与兼容性校验 |
| [官网与下载站](Website) | 站点结构、数据来源、部署 |
| [故障排查](Troubleshooting) | 坏包识别、CI 三类红、排障路径 |

## 开发

| 页面 | 内容 |
|---|---|
| [开发指南](Development) | 目录约定、静态检查、提交规范 |
| [测试与评测](Testing) | 单测、场景工具、提示词回归、真机清单 |

## 两条发布渠道

| 分支 | 渠道 | 包类型 | 版本名 |
|---|---|---|---|
| `main` | 稳定（偏旧，挑选用） | beta | `0.2.<buildNumber>-beta` |
| `nightly` | 每日构建 | dev | `0.2.<buildNumber>-dev` |

运行时闭包（`libnode.so`、三个 `libicu*`、`assets/agent-host/host-stdio.js`）、签名、包名**不允许有差异**；差异只允许在版本号、渠道标记与发布配置上。

## 仓库

- 代码：<https://github.com/xkx121029/Phtomt>
- 版本号真值：`version.properties`（`BUILD_NUMBER`）
- 发版细节：[docs/release-pipeline.md](https://github.com/xkx121029/Phtomt/blob/main/docs/release-pipeline.md)
