# 术语表

| 术语 | 含义 |
|---|---|
| **形态路由** | 把一次输入判定为手机操控 / 编码委托 / 纯对话三种执行形态之一 |
| **Provider** | 独立的设备能力 APK，提供无障碍、内置 Shizuku、Termux 三条通道 |
| **env 组件** | `targetSdk 28` 的执行环境 APK，PRoot + Alpine，负责设备内 `execve` |
| **运行时闭包** | `libnode.so` + 三个 `libicu*` + `assets/agent-host/host-stdio.js`，缺一即编码不可用 |
| **坏包** | 缺少运行时闭包的发布包，约 34 MB / 581 条目（正常包约 71 MB / 636 条目） |
| **BUILD_NUMBER** | `version.properties` 里的版本号真值，`versionCode` 直接取它 |
| **渠道** | `main`→beta、`nightly`→dev；只允许版本号与渠道标记不同 |
| **tag** | 发布标记，形如 `v0.2.<n>-beta` / `v0.2.<n>-dev` |
| **两道硬断言** | CI 中的签名校验与运行时闭包校验，任一不过即不出包 |
| **降级** | 动作或通道失败后按策略换通道/换做法，而不是直接失败 |
| **UserGate** | 危险动作前需要用户确认的关卡 |
| **LoopGuard** | 检测重复动作、防止原地打转的保护 |
| **页面指纹** | 页面结构摘要，用于判断执行后页面是否真的变化 |
| **元素树** | 读屏得到的控件树，比截图更可靠 |
| **Skill（技能）** | 写死的步骤编排，随包或用户提供 |
| **MCP** | 外接工具服务协议，扩展模型可调用的工具 |
| **AIDL** | Android 跨进程接口定义，Provider/env 与主应用之间的契约 |
| **artifact** | GitHub Actions 产出的构建产物，需经 API 获取，非 Release 直链 |
| **Gitee 补挂** | 由本机计划任务把 APK 附加到 Gitee Release 的自动化流程 |
| **detekt 基线** | 静态检查的已知问题清单，只减不增 |
| **PRoot** | 无 root 的用户态 chroot，用于在 Android 上跑 Alpine 环境 |
| **arm64-v8a** | 唯一打包的 ABI，x86 设备与模拟器不支持 |
