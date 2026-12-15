# Codex 模型路由器｜Codex Model Router

[英文说明](README.md) | **中文说明**

[![许可证：MIT](https://img.shields.io/badge/License-MIT-7c3aed.svg)](LICENSE) [![最新版本](https://img.shields.io/github/v/release/alanliuc-a11y/codex-model-router?display_name=tag&color=06b6d4)](https://github.com/alanliuc-a11y/codex-model-router/releases)

任务开始前，先推荐够用的模型和推理强度。你自己选好组合，再输入「执行」继续。不会暗中换模型，不改速度，也不保证固定的令牌节省比例。

## 支持 GPT-6.3 Astra 和 GPT-6.2 Sol

日常多步骤任务推荐 **GPT-6.2 Sol**，困难任务评估 **GPT-6.3 Astra**。机械任务和边界清楚的工作分别由 **GPT-6 Luna** 和 **GPT-6.1 Terra** 覆盖。较早的 Sol 6.1 和 Astra 6.2 只在你明确指定且客户端可选时使用。[官方模型说明](https://learn.chatgpt.com/docs/models)

## 第一步：把仓库地址发给 Codex 安装

复制下面整段话发给 Codex：

```text
请安装 https://github.com/alanliuc-a11y/codex-model-router 的 v1.7.0。先读 INSTALL.md，安装前让我点击选择 Plus / Pro 100 / Pro 200 / Pro 500，再安装对应策略。保留其他配置和现有更新提醒设置。
```

点击一次自己的订阅，安装后就记住对应策略，不用手打订阅名称。按钮需要客户端提供原生选择工具；不支持时暂停并说明原因。仓库说明不能强制所有客户端弹出按钮。安装指令已明确订阅时不再重复问。其他订阅或接口密钥计费暂不在这四项安装范围内。

| 选择 | 安装路径 | 策略 |
| --- | --- | --- |
| Plus | profiles/20-usd | 默认 6.2 Sol，沿用 Astra 推理强度转换 |
| Pro 100 | profiles/pro-100 | 默认 6.2 Sol，Astra 采用够用的推理强度 |
| Pro 200 | profiles/pro-200 | 默认 6.2 Sol，困难整合评估 Astra 中或高 |
| Pro 500 | profiles/pro-500 | 默认 6.2 Sol，返工代价高的整合优先评估 Astra 高 |

Astra 仍按任务复杂度和客户端可用性推荐。根目录旧通用 Pro 保留给已有该策略的用户。[安装流程](INSTALL.md)

### 手动下载安装

下载 [1.7.0 压缩包](https://github.com/alanliuc-a11y/codex-model-router/archive/refs/tags/v1.7.0.zip)。按上表选择路径，安装到 `<CODEX_HOME>/skills/` 下清单指定名称的文件夹，只保留一个活动路由器。

`SKILL.md`、`GLOBAL-ROUTING.md`、`version.json`、`agents/`、`references/` 和 `scripts/` 必须放在一起。已有安装先备份到技能目录外，只保留一个策略。

在已安装的技能目录运行：

**Windows 命令**

```powershell
.\scripts\global-routing.ps1
```

**其他系统命令**

```sh
sh ./scripts/global-routing.sh
```

需要可用的 Python 3.10 或更高版本，必要时使用程序完整路径。默认配置目录为 Windows 的 `%USERPROFILE%\.codex` 或其他系统的 `~/.codex`。配置保留其他规则及检查脚本，并备份改动。

默认每日检查不需要找设置、不需要打开终端，也不需要审核后台脚本。模型在你确认任务后，使用当前可运行的 Python 3.10 或更高版本检查。缺少运行环境或权限时继续任务；原有后台提醒仅作为可选功能。见[更新说明](references/updating.md)。

## 第二步：正常输入，不需要每句话加前缀

全局设置完成后，每句话、每个新对话都像平时一样输入。不是第一次写一次前缀就永久启用，真正起作用的是上面的全局配置。

1. 输入任务。
2. 查看模型和推理强度。
3. 在 Codex 中选好推荐组合。
4. 单独发送「执行」，继续原任务。

Plus 策略示例：

```text
模型：GPT-6.2 Sol；推理强度：中
原因：任务需要多步修改，并核对改动结果。
操作：在模型选择器中选择模型和推理强度，然后发送“执行”。
```

只有强制要求“只推荐、不执行”时，才加对应的 `$model-router-20` 或 `$model-router`。继续复杂任务时，不能因为上一项任务用了 Luna 或 Terra 就一直沿用。

## 什么时候用哪个模型？

| 工作 | 候选 | 常用起点 |
| --- | --- | --- |
| 规则明确的机械提取、表格整理或精确替换 | GPT-6 Luna | 轻或中 |
| 范围明确的资料写作、图表与界面解读、明确的软件操作或可检查的已知修复 | GPT-6.1 Terra | 中；判断少时用轻 |
| 细节密集但边界明确的视觉工作 | GPT-6.1 Terra | 高 |
| 多步开发、资料整合及超出 Terra 边界的工作 | GPT-6.2 Sol | 中；明确且容易验证时可用轻 |
| 功能联动、未知或反复失败的缺陷、跨系统追查原因 | GPT-6.2 Sol | 高 |
| 特别困难的单一领域或相互影响的多种原因 | GPT-6.2 Sol | 极高 |
| 真正困难的整合、协调或隐蔽错误代价高的任务 | GPT-6.3 Astra | 轻或中；高风险、难验证时用高 |

这些起点是项目策略，不是官方默认值或能力等价表。Luna 要求任务单一明确、不需要调查设计、容易验证。Terra 不负责反复失败、状态或权限联动、证据冲突及隐蔽错误代价高的工作；第一步看截图不代表整个复杂任务适合 Terra。

Astra 需要至少两个真实复杂信号，同时存在困难协调、长链条依赖或隐蔽错误风险。普通多文件或交付步骤本身不够；真正困难的任务不必先让 Sol 失败一次。

### 四个订阅策略的区别

四档日常工作统一选 6.2 Sol。Plus 将 Astra 轻或中转换成 6.2 Sol 极高，将 Astra 高及以上的常规推理档转换成 6.3 Astra 轻。三档 Pro 按任务难度评估 Astra 推理强度。用户明确指定且客户端支持时，优先采用用户选择。

### 可用选项与上下文

核对的 Codex 模型目录提供轻至最大，除 Luna 外也提供超强。使用可能委派任务的超强，需要确认用户授权。6.3 Astra 的持续模式可能消耗显著更多令牌，仅在用户明确要求且客户端支持时考虑。

Codex 默认上下文为 Astra 6.3 的 272,000 个令牌和 Sol 6.2 的 500,000 个令牌。使用 ChatGPT 登录命令行客户端时，Astra 6.3 需 0.177.1 或更高版本，Sol 6.2 需 0.166.0 或更高版本。以实际选择器为准。[模型与上下文](https://learn.chatgpt.com/docs/models) · [命令行兼容说明](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)

## 更新：说一句话即可，不用找设置

**从 v1.7.0 开始，每隔至少二十四小时，在首次确认执行任务后检查一次稳定新版。** 任务照常完成，有新版就在答复末尾提醒。之后的已确认任务只检查本地时间记录，不重复联网。确认执行前不检查，软件闲置时也不检查；这是模型按指令调用，不是系统定时推送，会有少量本地工具开销，普通工具及网络权限要求仍然适用。检查失败不影响任务，也不代表已经是最新版。

直接在 Codex 对话里输入：

- 「检查路由器更新」：立即检查，不升级。
- 「更新路由器」：授权备份后升级，保留原订阅策略。

如果旧版仍从原仓库检查更新，看到 Codex 对话里的新版提醒后，直接复制并发送「更新路由器」。[过渡版本](https://github.com/alanliuc-a11y/codex-model-router-gpt-6-1/releases/tag/v1.7.0)会保留订阅档位，并把后续更新检查切到正式仓库。提醒时间取决于本机旧版何时再次检查。

如果本机旧版更新器无法运行，可复制下面这句完成迁移：

```text
请将本机模型路由器迁移到 https://github.com/alanliuc-a11y/codex-model-router。按仓库 references/updating.md 的一次性迁移说明操作，保留当前订阅档位、其他配置和后台提醒状态，备份并校验。
```

这条备用途径使用正式发布压缩包里的新版更新器。完成后可以继续使用原来的检查和更新指令。[迁移说明](references/updating.md#one-time-migration-after-the-repository-rename)

更新会校验下载、保留完整备份并恢复可捕获的安装失败。文件校验不是独立安全签名；突然退出或恢复时无法写入，可能仍需人工处理。自定义过的技能文件或 Git 克隆目录应手动升级。[测试与恢复](docs/update-testing.zh-CN.md)

不向 GitHub 发送任务或凭据，但联网会透露普通网络信息。提醒不是系统推送，也不是点击链接就能安装。没有提醒，不等于已经成功检查并确认最新。

关闭可选后台提醒：`python scripts/router-update.py disable-hooks`。这不会关闭每日执行后检查；如需关闭每日检查，请另外明确告诉 Codex。路由需另外用全局脚本的 `-Disable` 或 `--disable` 关闭；预览用 `-Preview` 或 `--preview`。完整卸载前分别关闭两者。

## 历史流程截图

这些真实旧图仅展示切换与确认，不代表当前模型建议，也没有改名冒充 6.2 截图。

![旧版 Luna 示例](docs/screenshots/zh-00-luna-light-example.png)
![选择模型和推理强度](docs/screenshots/zh-01-switch-sol-high.png)
![输入执行继续](docs/screenshots/zh-02-confirm-execute.png)
![旧版 Astra 确认](docs/screenshots/zh-03-astra-confirm-execute.png)

## 验证与贡献

不承诺固定节省比例，不把旧模型成绩当作 6.2 成绩。更新器和打包测试不能证明模型推荐质量，请用[路由验收案例](docs/routing-cases.md)测试实际任务。

离线测试运行 `python -m unittest discover -s tests -v`；技能创建工具的 `quick_validate.py <技能目录>` 检查结构。发布清单由 `scripts/build-manifests.py` 生成。所有策略都附带价格、安装及更新规则。

见[更新记录](CHANGELOG.md)、[贡献说明](CONTRIBUTING.md)、[更新验收](docs/update-testing.zh-CN.md)和 [MIT 许可证](LICENSE)。

搜索关键词：节省 Codex 令牌、节省 token、GPT-6.2 Sol、GPT-6.3 Astra、ChatGPT Plus、ChatGPT Pro、模型路由、推理强度、更新提醒。
