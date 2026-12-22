# 上古影视工作流-FQLLG

横屏真人古装、仙侠、武侠短剧的 Seedance 2.5 视频制作插件，可以装进 Claude Code 和 Codex。

## 包含什么

| skill | 做什么 | 什么时候用 |
|---|---|---|
| `film-pipeline` | 总调度：判断下一步交给哪个 skill，记进度表和交接文件（素材表、接线单） | 按场推进时：说「开这一场」「这场做到哪了」「下一步做什么」 |
| `horizontal-cinematic-prompt-agent-v2` | 把分镜写成可直接生成的 Seedance 提示词，检查、返修；写得短：普通镜头一两句带过，重点镜头写细构图、运镜和眼神；场次记忆 | 主线 |
| `blender-greybox-previs` | 按平面图在本机 Blender 搭真实尺寸的灰模，摆人偶、编走位和运镜，导出给 Seedance 当参考的预演视频 | 可选：走位复杂、要锁定站位和运镜时 |
| `video-local-edit` | 在已有视频上局部修改，其余部分锁定不变 | 只在你点名时：说「视频编辑」「局部修改」「二次编辑」。光给视频、说哪里不对，走返修提示词重新生成 |
| `video-rephotography` | 保留已有视频的表演、对白和节奏，换机位重拍 | 只在你点名「换机位重拍」「补拍角度」时 |
| `video-depth-rerender` | 把已有视频转成深度视频（只留远近层次的黑白灰视频），当参考视频重新生成，换人物、换场景 | 只在你点名「深度视频」「转深度」「深度重渲染」时。只说换人物、换场景，走返修提示词重新生成 |

```
分镜 ─┬─ 不做灰模（默认）──────────┐
      └─ 做灰模 → 灰模预演 ────────┴→ 写生成提示词 → 上画布生成
                                                    ├→ 满意 → 转成片
                                                    ├→ 不满意（默认，给视频让 AI 看也算）→ 返修提示词 → 重新生成
                                                    ├→ 点名「视频编辑」「换机位重拍」→ 局部修改 / 换机位重拍 → 上画布
                                                    └→ 点名「深度视频」「转深度」→ 转深度视频 → 写生成提示词（换人物、换场景）→ 上画布
```

上画布的几步（传素材、建节点、提交生成、转成片、查进度）用画布自带的 MCP，本插件从 3.0.0 起不带画布工具。分镜本身不在本插件里做。说「开这一场」时，总调度会在当前文件夹建这场的项目文件夹和进度表，之后每一步做完都停下等你确认；提交生成、转成片只在你明确说时才做。示例见 [docs/示例项目/](docs/示例项目/README.md)。

## 安装

最省事的办法：把下面这句话原样发给 Claude Code 或 Codex，它会照这份 README 帮你装好。

> 请帮我安装「上古影视工作流-FQLLG」插件：按 https://github.com/pencil102411-cell/shanggu-film-pipeline-fqllg 这个仓库 README 里「安装」一节操作。装之前先按「装之前：撤掉旧版本」检查，有旧版本的先列出来问我。装完再按「检查深度视频工具」查一下这台电脑有没有转换工具，没有的先告诉我要装什么、多大、装到哪，问我要不要装。最后把结果告诉我。

下面的命令都在普通 PowerShell 窗口里运行（不用管理员）。

### 先准备

- **画布**：装好并打开画布（玄上、七色星沅等），登录自己的账号，并按画布自己的说明接好它自带的 MCP。本插件不带画布工具。
- **灰模**（用到时才要）：Blender 4.2 及以上、Python 3.9 及以上、Pillow、FFmpeg。第一次用时运行灰模的 `setup`，见 [安装与MCP.md](plugins/shanggu-film-pipeline-fqllg/skills/blender-greybox-previs/references/安装与MCP.md)。
- **深度视频**（用到时才要）：转换工具「离线深度视频」，只支持 Windows。它有 800 多 MB，不放在插件里；装完插件后按下面「检查深度视频工具」查一次，电脑上已经有就直接用，没有再装。

### 装之前：撤掉旧版本

以前单独装过旧版的，要先撤掉，否则同一句话会叫出两个同名 skill。没装过的跳过这一节。建议都先挪到一个备份文件夹，不要直接删。

- **Claude Code**：
  - 插件 `horizontal-cinematic-prompt-agent-v2@hengping-film-tools` 和插件市场 `hengping-film-tools`（用 `claude plugin uninstall …`、`claude plugin marketplace remove …`）。
  - `~/.claude/skills/` 下的 `blender-greybox-previs`、`video-local-edit`、`video-rephotography`。
- **Codex**：
  - Windows 定时任务「Codex - 横屏影视提示词 Agent 2.0 自动更新」，以及 `%LOCALAPPDATA%\Codex\horizontal-cinematic-prompt-agent-v2\`。**这个不撤，旧插件会被自动装回来。**
  - 插件 `horizontal-cinematic-prompt-agent-v2@hengping-film-tools` 和插件市场 `hengping-film-tools`。
  - `~/.codex/skills/` 下的 `blender-greybox-previs`、`video-rephotography`、`video-local-edit`、`horizontal-cinematic-prompt-agent-v2`。
  - `~/.agents/plugins/marketplace.json` 里的 `horizontal-cinematic-prompt-agent-v2` 条目，和 `~/plugins/horizontal-cinematic-prompt-agent-v2`。

Codex 的定时任务、旧插件、旧市场可以用这几行撤（第一行找到 Codex 的命令行程序；第二行删掉旧定时任务，没有就什么也不做；后两行卸掉旧插件、删掉旧市场，没有会提示找不到，不影响）：

```powershell
$codex = (Get-ChildItem "$env:LOCALAPPDATA\OpenAI\Codex\bin" -Filter codex.exe -Recurse | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
Unregister-ScheduledTask -TaskName 'Codex - 横屏影视提示词 Agent 2.0 自动更新' -Confirm:$false -ErrorAction SilentlyContinue
& $codex plugin remove horizontal-cinematic-prompt-agent-v2@hengping-film-tools
& $codex plugin marketplace remove hengping-film-tools
```

分镜 skill（`horizontal-storyboard-design`）不在本插件里，不用撤。

### Claude Code

第一条登记插件市场，第二条安装插件：

```
claude plugin marketplace add pencil102411-cell/shanggu-film-pipeline-fqllg
claude plugin install shanggu-film-pipeline-fqllg@shanggu-film
```

装完新开一个会话。之后直接说需求就会用到对应的 skill；也可以用全名调用，例如 `/shanggu-film-pipeline-fqllg:blender-greybox-previs`。

### Codex

Codex 的命令行程序藏在 `%LOCALAPPDATA%\OpenAI\Codex\bin\<一串字母>\codex.exe`，第一行先找到它：

```powershell
$codex = (Get-ChildItem "$env:LOCALAPPDATA\OpenAI\Codex\bin" -Filter codex.exe -Recurse | Sort-Object LastWriteTime -Descending | Select-Object -First 1).FullName
& $codex plugin marketplace add pencil102411-cell/shanggu-film-pipeline-fqllg
& $codex plugin add shanggu-film-pipeline-fqllg@shanggu-film
```

装完重启 Codex。在 Codex 里用 `$film-pipeline`、`$horizontal-cinematic-prompt-agent-v2` 这样的写法点名调用 skill。

### 检查深度视频工具

不做深度重渲染的可以跳过。这一步只是在电脑上找一找转换工具「离线深度视频」，不下载、不安装：以前装过（桌面或开始菜单有它的快捷方式、或装在常见位置）就会找到，并记住位置，以后直接用。

Claude Code（第一行找到插件装在哪）：

```powershell
$root = (Get-Content "$env:USERPROFILE\.claude\plugins\installed_plugins.json" -Raw | ConvertFrom-Json).plugins.'shanggu-film-pipeline-fqllg@shanggu-film'[0].installPath
powershell -NoProfile -ExecutionPolicy Bypass -File "$root\skills\video-depth-rerender\scripts\depth-tool.ps1" check
```

Codex：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\.codex\.tmp\marketplaces\shanggu-film\plugins\shanggu-film-pipeline-fqllg\skills\video-depth-rerender\scripts\depth-tool.ps1" check
```

显示「未安装」时，把命令末尾的 `check` 换成 `install` 再运行一次：这一次只打印要装什么、多大（下载约 370 MB，装好约 870 MB）、装到哪（默认 `%USERPROFILE%\.shanggu-film-pipeline-fqllg\offline-video-depth`），仍然不下载。确认要装，在末尾再加 ` -Yes` 运行，它会从本仓库的发布页下载、核对文件没被改过、解压。想装到别的位置，加 ` -InstallDir "D:\某个文件夹"`。

没提前装也没关系：第一次说「转深度」时，`video-depth-rerender` 会先做同样的检查，没有就先问你。

## 更新

Claude Code：

```
claude plugin marketplace update shanggu-film
claude plugin update shanggu-film-pipeline-fqllg@shanggu-film
```

Codex（`$codex` 的找法同上）：

```powershell
& $codex plugin marketplace upgrade shanggu-film
& $codex plugin add shanggu-film-pipeline-fqllg@shanggu-film
```

更新后新开会话才生效。

### 从 3.0.0 升级到 4.0.0

提示词改短了：15 秒的文戏一般 500–800 字，普通镜头一两句，只把一两个重点镜头写细。不用另外装东西。

- 旧的长版提示词照样能用，返修时照原样改；想换成短版，说一声「整条改成短版」。
- 打戏和特效戏的短写法还没出片验证过。效果不如以前，可以装回 3.0.0：

Claude Code：

```
claude plugin marketplace remove shanggu-film
claude plugin marketplace add pencil102411-cell/shanggu-film-pipeline-fqllg@v3.0.0
claude plugin install shanggu-film-pipeline-fqllg@shanggu-film
```

Codex（`$codex` 的找法同上）：

```powershell
& $codex plugin remove shanggu-film-pipeline-fqllg@shanggu-film
& $codex plugin marketplace remove shanggu-film
& $codex plugin marketplace add pencil102411-cell/shanggu-film-pipeline-fqllg@v3.0.0
& $codex plugin add shanggu-film-pipeline-fqllg@shanggu-film
```

装回以后会一直停在 3.0.0。想再用新版，同样先删，添加时去掉 `@v3.0.0`。

### 从 2.x 或更早升级到 3.0.0

3.0.0 起插件不带画布工具，画布改用它自带的 MCP（按画布自己的说明装）。升级后把旧的画布工具撤掉，否则 Codex 启动时会报这个工具启动失败。建议先挪到备份文件夹，不要直接删：

- **Codex**：删掉 `%USERPROFILE%\.codex\config.toml` 里 `[mcp_servers.xuanshang-canvas]` 那一段（画布自带 MCP 的登记别动），再挪走 `%USERPROFILE%\.codex\shanggu-film-pipeline-fqllg\` 里的 `start-canvas.ps1` 和 `canvas-venv-*` 文件夹（画布工具的依赖，约 50MB）。同一个文件夹里的 `update-plugin.ps1`、`update.log` 是自动更新用的，留着。
- **Claude Code**：更新插件后画布工具就不再启动；`%USERPROFILE%\.claude\plugins\data\shanggu-film-pipeline-fqllg-shanggu-film\` 里的依赖（约 50MB）没用了，可以挪走。
- 以前单独装过的旧画布插件 `xuanshang-canvas@xuanshang-tools`、`~/.agents/skills/xuanshang-canvas` 也一并撤掉。

Codex 也可以用仓库里的脚本更新，它会先比对版本，有新版才装：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\.codex\.tmp\marketplaces\shanggu-film\tools\update-plugin.ps1"
```

想让 Codex 自动更新，把上面的 `update-plugin.ps1` 换成 `register-auto-update.ps1` 运行一次，会注册一个 Windows 定时任务（每次登录和每天中午 12 点各检查一次）；不想要了，同一条命令末尾加 ` -Remove` 再运行一次即可撤销。

## 仓库结构

```
.claude-plugin/marketplace.json      Claude Code 插件市场
.agents/plugins/marketplace.json     Codex 插件市场
plugins/shanggu-film-pipeline-fqllg/
├─ .claude-plugin/plugin.json        Claude Code 插件清单
├─ .codex-plugin/plugin.json         Codex 插件清单
├─ skills/                           6 个 skill（总调度 + 5 个工作 skill）
└─ shared/                           几个 skill 共用的 Seedance 平台说明、素材引用写法、信息来源标注
docs/                                示例项目、演示视频、旧仓库的更新记录（不随插件安装）
tools/
├─ check.py                          一致性检查
├─ update-plugin.ps1                 Codex 检查并更新插件
└─ register-auto-update.ps1          注册 / 撤销 Codex 自动更新的定时任务
```

## 给维护者

- 改完任何东西，在仓库根目录运行 `python -B tools/check.py`，全部通过再发布。
- 发新版要改 3 处版本号，必须一致：`.claude-plugin/marketplace.json` 里的插件条目、插件的 `.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`。
- 插件不带画布工具（3.0.0 起画布用它自带的 MCP）。画布的引用写法、限制有变化时，改 `shared/素材引用写法.md` 和 `shared/Seedance平台.md`。
- 提示词 skill 每次必读的四份（`SKILL.md`、`写法.md`、`实测教训.md`、`重点镜头招式.md`）加起来不超过 6000 个汉字，检查脚本会查。每次必读的名单要改，`SKILL.md` 和检查脚本里的 `MUST_READ` 一起改。要加一条，先看能删哪条；新教训要有看片依据，出处记进 `教训出处.md`。
- 平台限额、任务类型、引用写法这类几个 skill 都要用的知识，只写在 `shared/` 里，各 skill 指过去，不要再各抄一份。
- 深度视频转换工具的安装包不放进仓库（GitHub 不收超过 100 MB 的单个文件），放在发布页（Releases）`depth-tool-<版本>` 这个标签下。换新版时：重新打包上传，再改 `skills/video-depth-rerender/scripts/depth-tool-package.json` 里的版本、下载地址、大小和 SHA256（文件的校验码，用来确认下载的文件没被改过）。安装包没上传或这几项对不上，别人安装时会下载失败或校验不通过。

## 许可

代码和规则文字使用 MIT 许可，见 [LICENSE](LICENSE)。

`plugins/shanggu-film-pipeline-fqllg/skills/video-rephotography/references/scenario-original-prompt.txt` 是第三方公开发布的提示词原文副本，不在 MIT 许可范围内，版权归原作者（来源见该 skill 的 README）。

发布页上的深度视频转换工具安装包同样不在 MIT 许可范围内。它带有第三方组件：FFmpeg（GPL v3 许可）、Depth Anything V2 Small 模型（Apache-2.0 许可）、PyTorch 等，许可说明和源码地址在安装包的 `licenses/` 文件夹里。

## 来源

本仓库由下面 5 个仓库合并而来，括号里是合并时的版本：

- [horizontal-cinematic-prompt-agent-plugin](https://github.com/pencil102411-cell/horizontal-cinematic-prompt-agent-plugin)（`b96e76a`）
- [xuanshang-canvas](https://github.com/pencil102411-cell/xuanshang-canvas)（`2e82965`，3.0.0 起已移除）
- [blender-greybox-previs](https://github.com/pencil102411-cell/blender-greybox-previs)（`8ee5329`）
- [video-local-edit](https://github.com/pencil102411-cell/video-local-edit)（`64feb23`）
- [video-rephotography](https://github.com/pencil102411-cell/video-rephotography)（`b3104da`）

提示词插件以前的更新记录见 [docs/history/](docs/history/horizontal-cinematic-prompt-agent-v2-CHANGELOG.md)。
