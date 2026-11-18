# 界面、主题与浮层

## 浮层服务

| 组件 | 作用 |
|---|---|
| `FloatingWindowService` | 任务运行时的主浮窗 |
| `FloatingUi` / `MarqueeView` | 顶部光带与滚动文字 |
| `CursorOverlayService` | 操作光标可视化 |
| `PageMarkOverlayService` | 页面标记（可点区域提示） |
| `AgentTileService` | 快捷开关磁贴 |
| `AgentStatusWidgetProvider` | 桌面小组件 |
| `SuccessMarkView` | 完成动效 |
| `AgentStatusStore` | 状态单一来源 |
| `OverlayMotion` | 动效参数集中管理 |

浮层只读 `AgentStatusStore`，不自己推断任务状态。

## 主题的四条轴

主题不是“换颜色”，而是四条独立可调轴（详见 `docs/ui-theme-handoff.md`）：

1. **色板**（主色、容器、描边）
2. **材质**（玻璃模糊、透明度、噪点）
3. **排版**（字阶、字重、行高）
4. **动效**（时长、曲线、幅度）

令牌对照表在文档第 2 节；新增第三套皮肤需要改的文件在第 3 节列全，照表改即可，不要在页面里写死色值。

## 刻意固定、不随皮肤变化的值

- 危险操作的语义色（删除、拒绝）；
- 任务状态色（成功 / 失败 / 降级）；
- 无障碍对比度下限。

这些值改错会直接影响可用性，文档第 4 节说明了原因。

## 动效约束

- 动效只做“状态变化提示”，不做装饰性循环动画；
- 浮层动效不能阻塞任务执行；
- 低端机可关闭材质模糊，布局不能跟着变。

## 页面组织

`ui/` 下每个页面拆成“入口 + 职责文件”，例如 `settings/` 有 `SettingsScreen`、`SettingsHome`、`SettingsVisual`、`SettingsComponents`、`SettingsQuickPanel`。改样式优先动 `*Visual` 与 `components/`，不要改入口文件。

## 相关文档

- `docs/ui-refresh-plan.md`：界面焕新的阶段计划
- `docs/ui-theme-handoff.md`：主题轴与令牌交接
- `docs/brand-vi.md`：品牌视觉规范
