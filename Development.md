# 开发指南

## 目录约定

完整结构见仓库 README 的目录树，几个原则：

- **页面单一职责**：`ui/` 下一个页面拆成“入口 + 多个职责文件”，不要把所有逻辑塞进一个 Composable 文件。
- **纯函数下沉**：参数解析、格式化、指纹计算等放纯函数文件（如 `OpsArgs`、`Formatters`），便于单测。
- **判定只留一处**：任务形态在 `TaskKindDetector` / `TaskRoute`，通道优先级在 `ChannelLadder`，不要在多个入口重复判定。
- **AIDL 契约单独成模块**：`provider-api/`、`env-api/`，两端共用，禁止互相引用实现。

## 代码规模（参考）

`app` 主模块约 340 个 Kotlin 源文件、8.7 万行；单元测试 118 个文件、1221 个 `@Test`；`provider` 29 个源文件；`env` 4 个。改动前后跑一遍测试，不要凭“应该没影响”判断。

## 静态检查

- detekt 基线在 `config/detekt/`，**只减不增**：新代码不应往基线里加条目。
- 提交前建议：

```bash
./gradlew :app:detekt :app:testDebugUnitTest
```

## 提交与分支

- 提交信息沿用 `type(scope): 说明`，常见 type：`feat`、`fix`、`chore`、`docs`、`ci`、`build`、`refactor`、`perf`、`test`。
- 两条长期分支：`main`（稳定，beta 包）与 `nightly`（每日，dev 包），规则见 [渠道模型](Channels)。
- 合并方向固定 `nightly` → `main`，用 merge；**不要 rebase、不要 squash** 已验证的提交。

## 调试通道

`app/src/debug` 有一整套仅 debug 变体的日志转发：`LogServerCore` / `LogTransferSession` / `UsbDebugWatcher`，把 logcat 与应用内日志经本机端口推给 `tool/hpa_log_receiver.py`。release 包里不存在这段代码，所以不要依赖它排查用户现场问题。

## 随包资产

以下两类由脚本生成，**必须入库**，改动后要一起提交：

- `app/src/main/assets/agent-host/host-stdio.js`（`tool/bundle_host.mjs`）
- 编码运行时 so（`tool/bundle_runtime.py`）

## 文档索引

仓库 `docs/` 下有发版链路、项目结构、构建模块、界面规范、虚拟副屏设计等文档；改对应模块前先读相关篇。
