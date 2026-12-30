# Mono Pipeline 接入与操作说明

<!-- 创建日期：2026-11-13（Asia/Shanghai）；创建人：Codex；更新日期：2026-12-30；功能：说明在 CyouCode 中发起测试、查看结果和首次接入的方法；参数：Windows Mono Development 测试包、原用例及本轮授权。 -->

## 三步跑一次测试

已有接入 Pipeline 的 Windows Mono Development 测试包时，直接在 CyouCode 对话中调用 `$mono-pipeline-functiontest`。不用安装 Unity CLI，也不用手动运行 `.bat` 或编写 JSON。

1. 在 CyouCode 打开已部署技能的游戏项目。找到测试包的 `.exe` 完整路径，游戏可以先不开。
2. 在对话框选择 `$mono-pipeline-functiontest`，发送下面这段话。把示例路径换成本机路径，按本轮实际许可调整授权。示例自带一条用例，无需附件。
3. 等待 CyouCode 返回结果。打开它给出的 `functiontest-report.md`，搜索 `ZL-01`，核对实际看到的等级、奖励列表和判定依据。若中断，先看停在哪一步。

```text
$mono-pipeline-functiontest
使用 D:\TestBuild\Game.exe，只执行下面这一条用例。
ZL-01 查看战令页面
前置：战令活动开放，当前测试账号已解锁战令。
步骤：进入战令页，查看当前等级和奖励列表。
预期：页面显示当前战令等级，奖励列表至少显示一项。

允许启动或连接这个测试包、用当前测试账号登录、进入战令页并用脚本读取页面状态。
不换号、不发资源、不领奖、不消费、不上传。
请返回本轮结论、实际观察结果和本地报告路径；无法执行时说明原因。
```

## 换成自己的用例

已有用例文件时，把文件附到对话里，或给出本机完整路径。下面是整份执行的例子；只测部分时，把“全部用例”改成文件中的原编号，并保留原前置、步骤和预期。

```text
$mono-pipeline-functiontest
使用 D:\TestBuild\Game.exe，执行附件《上阵测试用例.md》的全部用例，不重新生成。
允许启动或连接游戏、登录当前测试账号、用脚本读取状态，按用例操作并保存测试阵容。
不换号、不发资源、不消费、不上传。请返回各状态数量、未完成的用例编号、原因和本地报告路径。
```

只有需求文档时，可从 `$functiontest-workflow` 开始，明确写“先生成用例，执行阶段使用 `$mono-pipeline-functiontest` 测试指定 PC 包”。父流程已确认的用例和授权会沿用，无需再发起一次测试。

## 看结果和处理中断

先看报告里的原用例总数、已有结论数和缺口，再看每条用例的证据。没有结论的用例单独列出，不计入下列四种状态。

| 状态 | 含义 |
| --- | --- |
| `passed` 通过 | 原前置、步骤和预期均已验证，结果符合预期。 |
| `failed` 失败 | 有证据表明至少一项实际结果与原预期不符。 |
| `blocked` 受阻 | 缺少必要权限、环境或前置条件，或用户要求停止。 |
| `test_inconclusive` 未定论 | 已尝试验证，但证据不足以判断通过或失败。 |

| 遇到的情况 | 怎么处理 |
| --- | --- |
| 游戏已开，或启动后迟迟没有进展 | 提供同一个 `.exe` 的完整路径，Agent 会优先复用。启动默认最多等 30 秒，就绪即继续；超时先核对包和启动状态，不重复开游戏。 |
| 能登录但进不了战令页 | 核对活动时间和账号解锁条件。允许换号时，明确给出备用测试账号 ID、顺序及重启许可。换号另开一轮，保留旧轮缺口。 |
| 对话中断，不确定操作是否生效 | 在原对话发送“先查本轮状态；确认未冻结且没有待确认动作后，先处理当前用例，再继续未开始的用例。不要重做已执行或结果未知的操作。” |
| 提示技能清单不一致 | 停止测试，保留差异交维护者核对。不要自行刷新清单或覆盖本地改动。 |
| 原用例或授权文件被修改 | 保留本轮目录。若只生成 `functiontest-interrupted-summary.md`，它是中断诊断，不能当作正式报告。 |

## 首次接入和依赖

日常执行只需将 [mono-pipeline-functiontest](../../.agents/skills/mono-pipeline-functiontest/) 整个目录放到目标项目的 `.agents/skills/` 下，并准备 Python 3.10+ 和已接入 Pipeline 的 Windows Mono Development 测试包。仓库不含游戏包。可让 CyouCode 先做一次检查：

```text
$mono-pipeline-functiontest
仅离线检查当前项目的技能目录、交付清单和 Python 版本，列出缺项。不要启动游戏或执行用例。
```

执行技能本身只用 Python 标准库，无需额外安装 Python 包、Unity Editor、Unity CLI 或 Unity MCP。使用本地 Word、Excel 处理工具时再看[可选依赖清单](../../Tools/AI/requirements-functiontest.txt)。读取游戏日志、截图、用测试指令补资源或上传报告，都要单独明确许可。

### 仅供打包人员

已有兼容包时，更新技能、用例或文档无需重新打包。首次接入、修改包内代码或需要新增包内能力时，再按[编辑器依赖与迁移说明](MonoPipeline编辑器依赖与迁移.md)核对工程和构建流程。使用 GameClient 构建菜单也无需额外安装 Unity CLI。

下表是仓库随附的 [7 个 Unity 离线包](../../Packages/)及锁定版本。逐包核对现有工程，保留目标项目的依赖声明和锁文件，不要整目录覆盖。

| Unity 包 | 版本 |
| --- | --- |
| `com.unity.pipeline` | `0.6.0-exp.1-unity2022` |
| `com.unity.nuget.mono-cecil` | `1.11.5` |
| `com.unity.ugui` | `1.0.0` |
| `com.unity.inputsystem` | `1.14.0` |
| `com.unity.nuget.newtonsoft-json` | `3.2.1` |
| `com.unity.test-framework` | `1.1.33` |
| `com.unity.ext.nunit` | `1.0.6` |

Unity 内建模块由编辑器提供。GameClient 还依赖目标工程已有的 GameFramework、HybridCLR 和 SDK 构建链。维护者可查阅[交付契约](../../.agents/skills/mono-pipeline-functiontest/references/delivery-contract.md)和[固定登录流程](../../.agents/skills/mono-pipeline-functiontest/references/login-navigation.md)。

## 修改记录

2026-11-13，Codex：新增简明接入与操作说明，明确使用者直接在 Agent 调用技能；手动 `.bat`/CLI 归为维护诊断入口，并区分日常运行依赖与首次接入/构建所需 Unity 包。未修改父 Workflow、Skill 执行代码、游戏业务源码或 PC 包。

2026-12-30，Codex：增加战令单例、上阵附件和离线检查示例，说明报告判读、中断处理与打包依赖。
