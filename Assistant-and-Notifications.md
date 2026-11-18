# 数字助理与通知

## 数字助理

应用可以作为系统默认助理：长按 Home 键、语音唤醒、选中文字后调用，都能直接进入任务。

| 组件 | 作用 |
|---|---|
| `feature/assistant/VoiceInteractionService` | 系统助理入口，接收语音与文本 |
| `AssistantRolePlanner` | 判断能否/是否该申请为默认助理，输出纯数据 |
| Assist 上下文 | 当前界面与选中内容，作为任务初始上下文 |

契约细节见仓库 `docs/assistant-role-contract.md`，要点：

1. UI 只从系统读 4 个事实字段，不做自己的判断；
2. 调 `AssistantRolePlanner.plan(facts)` 得到纯数据结论；
3. 跳转候选按顺序 resolve，失败自动试下一个；
4. 文案由 Planner 给，UI 不改写；
5. 已知限制以文档为准（不同 ROM 的助理入口差异很大）。

## 通知

| 组件 | 作用 |
|---|---|
| `NotificationListenerService` | 汇总通知流 |
| 通知存储 | 按时间与来源索引，供任务引用（如“把刚才那条验证码填进去”） |

通知内容属于敏感数据：只在本地索引，不进入模型上下文，除非任务明确需要且用户已授权。

## 任务降级提示

引擎判定任务被降级或失败时，通过 `TaskNoticeStore` 把结构化提示交给界面，由 `TaskNoticePresentation` 决定展示形态（浮层 / 通知 / 页内条）。

契约见 `docs/task-notice-contract.md`，要点：

- 数据出口单一，界面不自己推断原因；
- 同一次任务内去重，避免刷屏；
- 生命周期跟随任务，任务结束即清理；
- UI 只负责呈现，不改写文案语义。
