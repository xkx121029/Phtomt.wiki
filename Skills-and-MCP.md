# 技能与 MCP

两种扩展方式：**技能**是写死的步骤编排，**MCP** 是外接工具服务。两者都受同一套执行网关约束。

## 技能

| 组件 | 作用 |
|---|---|
| `SkillCatalog` | 发现可用技能（随包 + 用户） |
| `SkillRegistry` | 注册与元数据（名称、参数、适用场景） |
| `SkillRunner` | 执行入口，统一超时与错误 |
| `SkillCompat` | 旧格式兼容 |
| `SkillParamInferencer` | 从自然语言推断参数 |
| `MacroStepExpander` | 宏展开成步骤序列 |
| `AcaSkillCatalog` | 随包 skill 落盘与扫描 |

随包技能放在 `app/src/main/assets/skills/`，例如编码手册 `happyac-coding`（`skill.json` + `prompt.md`）。

## MCP

| 组件 | 作用 |
|---|---|
| `McpClient` | 单连接：握手、列工具、调用 |
| `McpManager` | 多服务生命周期与路由 |
| `McpMarketplace` | 常用服务清单与安装引导 |
| `McpRetryPolicy` | 超时与重试策略 |

MCP 工具返回的内容视为**外部输入**：不直接当作指令执行，先由决策层判断。

## 执行网关

`feature/skill/SkillExecutionGateway` 是所有扩展调用的唯一出口：

1. 校验参数（类型、范围、必填）；
2. 检查当前形态与通道是否允许；
3. 执行并统一记录耗时与结果；
4. 失败按策略重试或降级，不向上抛原始异常。

## 写一个新技能

1. 在 `assets/skills/<name>/` 建 `skill.json`（元数据 + 参数）与 `prompt.md`（给模型看的说明）；
2. 参数尽量少，能从上下文推断的不要显式问；
3. 步骤要可验证——每步之后能判断是否成功；
4. 本地跑一遍 `SkillRunner`，确认失败路径也会给出可读原因。

## 安全边界

- 技能不能绕过通道权限；
- MCP 不接触用户密钥，密钥只由主应用注入到请求头；
- 技能执行产生的中间文件默认放应用私有目录。
