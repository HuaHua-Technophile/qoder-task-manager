<p align="center">
  <a href="https://huahua-technophile.github.io/qoder-task-manager/"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/qoder-task-manager@main/skills/qoder-task-manager/assets/banner-1280.png" width="960" alt="Qoder Task Manager · Qoder 本地任务与工作区管理"></a>
</p>

<h1 align="center"><a name="qoder-task-manager"></a><a name="️-qoder-task-manager"></a>🗃️ Qoder Task Manager</h1>

<div align="center">
  <a href="#guide-13"><img alt="Windows" src="https://img.shields.io/badge/Windows-6252ac?style=flat-square"></a>
  <a href="#guide-3"><img alt="Python 3.9+" src="https://img.shields.io/badge/Python%203.9%2B-087c90?style=flat-square"></a>
  <a href="#guide-9"><img alt="Qoder CLI" src="https://img.shields.io/badge/Qoder%20CLI-7250bd?style=flat-square"></a>
</div>

<div align="center">

**给 Qoder 的本机任务换上以后能搜到的标题。** 从一条会话导出开始，先核对旧标题和新标题，再决定是否写回。要换工作区时，也可以一起处理会话文件、项目记忆和相关产出。

</div>

<p align="center">
  <a href="#快速开始">看一条改名</a> · <a href="#迁移与工作区">迁移工作区</a> · <a href="#安装">安装</a>
  <br>
  <a href="https://huahua-technophile.github.io/qoder-task-manager/">项目站点</a> · <a href="https://github.com/HuaHua-Technophile/qoder-task-manager/releases/tag/v1.7.2">发行版 v1.7.2</a> · <a href="https://skillhub.cn/skills/user_3c4d2464/qoder-task-manager">SkillHub</a>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/qoder-task-manager@main/docs/showcase/rename-preview.png"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/qoder-task-manager@main/docs/showcase/rename-preview.png" width="960" alt="Qoder CLI 的虚构任务试跑，依次显示原有标题、待写入的标题和未写入状态。"></a>
  <br><sub>实际 CLI 输出 · 使用独立的虚构任务 · 点击查看原图</sub>
</p>

> [!TIP]
> 第一次只选一条。试跑应列出一条待导入任务，并显示「未写入」。认准任务 ID，再核对旧标题与新标题。

Windows · Python 3.9+。需要一个本机已产生任务的 Qoder 客户端。WorkBuddy、Qoder 或其他能加载 SKILL.md 的宿主都可以调用该技能，处理的数据始终来自 Qoder。

> Inspect, rename and move local Qoder tasks. Preview proposed changes first, then keep the save manifest for restoration.

<a name="为什么需要它"></a>

## 🤔 为什么需要它

会话开头可能只是「帮我查一下这个问题」，最后却交付了一个能复用的报告。用开头做标题，隔几天回列表容易找不到。整理的重点是读懂最后的成果，再用主题和动作给任务一个稳定的名字。

| 想做什么 | 从这里读 |
| --- | --- |
| 先列出本地任务，一次只试一条 | [快速开始](#快速开始) |
| 同一任务后来又有新会话 | [增量重命名](#挂定时任务增量重命名) |
| 挪到别的工作区，同时保留相关文件 | [迁移与工作区](#迁移与工作区) |
| 用虚构数据先验证整个操作 | [在隔离环境里演练](#在隔离环境里演练) |
| 查询字段、输出、恢复选项 | [命令总览](#命令总览) · [文档](#文档) |

<a name="工作流"></a>

## 🔀 工作流

~~~mermaid
flowchart TD
    accTitle: Qoder 单条任务的改名流程
    A["① 选中一条任务并导出会话"] --> B["② 拟定标题，保存 titles.json"]
    B --> C["③ 试跑，核对任务和旧 / 新标题"]
    C --> D{"确认写入？"}
    D -->|先不改| E["保留试跑结果"]
    D -->|确认| F["写回并保留备份"]
    F --> G["重新打开 Qoder，核对标题"]
~~~

例如，下面这条是从测试夹具构造的虚构任务：

| 旧标题 | 从会话里确认的结果 | 待写入的标题 |
| --- | --- | --- |
| 旧标题甲需要被替换 | 会话被导出，标题需要补上这次实际的检查动作 | `[归档] 整理测试会话并核对命名清单` |

打开导出的文本，把目标、后续变更和最终落点都读一遍。导出包含用户和助手的文本轮次，默认每条用户消息保留 4,000 字符，每条助手消息保留 1,500 字符。超长消息保留开头和结尾，并标明中间省略的字数。工具调用只有摘要，实际产出可以回到原会话核对。需要更多上下文可以调 `--user-cap` / `--assist-cap`。批量处理时用 `--shards` 按文本长度分组，让每组阅读量接近。

<a name="安装"></a>

<a name="guide-3"></a>

## 📦 安装

从 [v1.7.2 发行版](https://github.com/HuaHua-Technophile/qoder-task-manager/releases/tag/v1.7.2)取包。`-dir` 解压后带一个 `qoder-task-manager/` 目录，适合放入宿主的技能目录。`-root` 解压后直接出现 `SKILL.md` 等文件，适合先建好同名目录或接收技能根目录内容的导入器。

也可以从仓库安装，以下命令在仓库根目录执行。

~~~powershell
git clone https://github.com/HuaHua-Technophile/qoder-task-manager.git
cd qoder-task-manager
python install.py --to "$env:USERPROFILE/.qoder/skills"
~~~

默认 `python install.py` 安装到 `~/.workbuddy/skills`。可改用 `--to` 指定技能父目录，或者用 `--targets all` 安装到 WorkBuddy、Qoder 和 `.agents` 的三处目录。各宿主的技能目录与手动安装示例见[安装参考](skills/qoder-task-manager/references/install.md)。

安装以后，在技能目录里先跑 `python scripts/qoder_sessions.py --version`，再跑 `doctor`。如果宿主还没有列出技能，先核对目录名和 `SKILL.md` 中的 `name`，再让宿主重新加载。

<a name="快速开始"></a>

## 🚀 快速开始

以下命令从已安装的技能目录运行。先用自己的一个本地任务练习，替换示例中的任务 ID。若只想体验流程，可以跳到[隔离演练](#在隔离环境里演练)。

~~~powershell
python scripts/qoder_sessions.py doctor
python scripts/qoder_sessions.py list --limit 20
python scripts/qoder_sessions.py rename --export --ids 11111111 --out ./exp
~~~

在导出的文本里核对主题、交付结果、当前状态。以完整 UUID 为准，下面是前文虚构任务的 `titles.json`。

~~~json
[
  {
    "sid": "11111111-1111-4111-8111-111111111111",
    "new_title": "整理测试会话并核对命名清单",
    "category": "归档"
  }
]
~~~

脚本接受完整 UUID 或唯一的 8 位前缀。`category` 会补成 `[归档] ` 前缀。默认标题长度是 12–30 字符，含前缀和空格。批量格式见[示例清单](skills/qoder-task-manager/examples/titles.example.json)。

~~~powershell
python scripts/qoder_sessions.py rename --import ./titles.json --require-prefix
~~~

这一条虚构任务的终端输出见[首屏试跑原图](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/qoder-task-manager@main/docs/showcase/rename-preview.png)。

这张图保留了上面命令针对虚构任务的实际输出。点图可看原尺寸。

先核对计划里的 ID、旧标题、新标题和跳过原因。一个标题已经合适时可能列入 `[SAME]`，应用后仅更新判断留痕及相应的标题来源记录。确定要写入时，给同一命令加 `--apply`。操作默认库时，可以同时加 `--require-closed`，等 Qoder 退出后再写。完成后重新打开 Qoder 检查侧栏，并保存终端回报的备份路径。

<a name="挂定时任务增量重命名"></a>

## 🕒 挂定时任务（增量重命名）

`--pending` 可以减少每轮要读的文本。从上次确认后再有对话的任务和标题仍未定稿的任务开始。

~~~powershell
python scripts/qoder_sessions.py rename --export --pending --out ./exp
python scripts/qoder_sessions.py rename --import ./exp/titles.json --require-prefix
~~~

第二条命令之前，由 Agent 阅读导出文本并填写标题。开始使用系统计划任务或宿主自动化时，可以先让它产出待确认清单。只有在用小范围试过并确定写入规则后，再将 `--apply` 加入对应流程。多人分片时，请先合并候选标题再预览写入计划。

| 看到的任务 | 增量判断 |
| --- | --- |
| 标题未定稿，且已有用户消息的本机任务 | 重新判断 |
| 上次判断以后又产生了新对话 | 即使跨天也会重新判断 |
| 标题仍合适 | 采用 `[SAME]` 更新判断时间 |
| 没有改名留痕的老任务 | 用 `--pending-since` 的兜底窗口，默认 `yesterday` |

判断记录保存在 `extra_json.qoderCm` 的 `title`、`renamedAt` 和 `by` 字段。增量导出时可加 `--respect-manual` 跳过能识别出的手工改名。诊断分片和候选错配时，先看 [Agent 分片手册](skills/qoder-task-manager/references/subagent-playbook.md)。

<a name="迁移与工作区"></a>

## 🗂️ 迁移与工作区

从 Qoder 的任务侧栏还要能打开会话和相关文件。迁移时先核对任务 ID、当前工作区和目标工作区的根路径。在 `workspace list` 的设备列确认目标是本机工作区。

~~~powershell
python scripts/qoder_sessions.py workspace list
python scripts/qoder_sessions.py move --to Archive --ids 11111111
~~~

`Archive` 是示例目标名称。用自己的真实名称和任务 ID 替换。计划确认后才加 `--apply`。适合批量时，改用受支持的筛选式，例如 `--filter "cwd contains NAS"`。筛选只支持 `and` 连接与文档中的比较运算。

| 需求 | 操作 |
| --- | --- |
| 迁移一个任务及其可定位的资料 | 默认迁移归属和相关会话文件、项目记忆及可识别的产出 |
| 只改数据库归属 | 加 `--metadata-only`，原路径下会话和资料仍需自行核对 |
| 维护工作区 | `workspace new / rename / retarget / archive / unarchive / delete` |
| 已改工作区路径，会话文件仍在旧位置 | 先试跑 `repair`，检查它找到的文件和目标路径 |
| 想复原已写入的批次 | 取写入时给出的 `batch.json`，先试跑 `rollback --batch <清单> --yes` |

默认迁移会尝试为产出保留旧路径的硬链接。核验时从目标工作区重开任务，再点原会话里的产出链接。跨卷等无法创建硬链接的情形要看运行报告。同名产出文件先备份。若用 `workspace retarget` 修改根路径，项目目录仍需另外核对。工作区删除是带 `--yes` 的软删除，涉及该工作区任务，请检查计划后再决定。

<a name="写回后怎么验收"></a>

## ✅ 写回后怎么验收

| 刚完成的操作 | 先查看 | 再核对 |
| --- | --- | --- |
| 改名 | 清单里的任务 ID 和最终标题 | 重启 Qoder，打开同一条任务确认历史能读 |
| 迁移 | 目标工作区和当前任务数 | 会话、项目记忆及旧产出链接。关注报告里跳过或无法建立硬链接的项目 |
| 调整工作区根路径 | 新路径是否可用 | 先跑体检，再按需预览 `repair`，看脚本找到的源目录与目标目录 |

保留这次的备份路径。如果只改错一个标题，用对应的单条清单。批量回退时优先复查那一批的 `batch.json`，先看包含哪些对象。需要恢复整库时，先通过 `backup --list` 核对要用的文件和时间，退出 Qoder 后再操作。


<a name="在隔离环境里演练"></a>

## 🧪 在隔离环境里演练

从仓库根目录可运行测试夹具。测试为每个用例创建临时 SQLite、会话目录、工作区根路径和备份目录，覆盖改名、迁移与回滚。

~~~powershell
python -m unittest discover -s skills/qoder-task-manager/tests -v
~~~

自己制作夹具时，把数据库、会话和项目文件、备份分别放在临时目录。数据库记录里的工作区根目录和产出索引也要指向这些目录。显式传入三个路径，避免只切换数据库却继续引用原会话目录或工作区。

~~~powershell
python scripts/qoder_sessions.py --db ./sandbox/db/main.sqlite --qoder-home ./sandbox/home --backup-dir ./sandbox/backups doctor --deep
~~~

这里的 `sandbox` 是你已备妥的虚构数据夹具。先比对 `doctor` 回报的库路径、工作区和会话目录，再做单条改名或迁移。如果要连默认数据库路径的探测也一并隔离，可在测试子进程内把 `APPDATA` 和 `LOCALAPPDATA` 指向临时目录。

CLI 会把会话文本导出到指定的本地目录。后续如果请使用远程模型的宿主拟标题，宿主可能把读到的文本发送给所选服务。先选定适合交给该宿主的会话。

<a name="命令总览"></a>

<a name="guide-9"></a>

## ⌨️ 命令总览

| 命令 | 用途与写入时机 |
| --- | --- |
| `doctor` | 七项基础检查。`--deep` 另查任务文件、目录一致性、项目记忆、产出索引和孤立项目目录 |
| `list` | 读任务列表。可以按关键字、工作区、`cwd` 和时间筛选，并控制是否包括删除项或影子任务 |
| `rename --export` | 导出会话文本及索引。`--pending` 可选增量，`--shards` 可分片 |
| `rename --import` | 核对标题计划。加 `--apply` 才写回 |
| `move` | 预览或应用任务的跨工作区迁移 |
| `workspace` | 查询或维护工作区。写入操作需要 `--apply` |
| `repair` | 找出并补搬不在预期目录的会话文件 |
| `backup / rollback` | 创建整库快照，按单条清单、批次或快照恢复 |

命令支持 `--json` 输出，具体字段与空结果形式见[版本记录](skills/qoder-task-manager/CHANGELOG.md)。

<a name="安全设计"></a>

## 🛡️ 安全设计

- **先看改动范围。** 影子任务只供检查，写操作针对本机任务。脚本保留任务正文和全局记忆，通常也不需要处理 FTS 索引。
- **按行和文件留档。** 写操作备份涉及的对象。批量按任务执行，个别失败后要看成功、失败和跳过计数。破坏性操作额外产生整库快照，默认保留最近十份。
- **按需要恢复。** `rollback --manifest` 对应单条记录，`rollback --batch` 对应一次批处理。试跑也需要 `--yes` 确认，实际恢复另加 `--apply`。带 `--backup` 的整库恢复会覆盖数据库文件，务必先退出 Qoder，并确认快照与当前工作区对应。
- **重启后检查。** 常规数据库写入允许 Qoder 运行时进行，并有 `--require-closed` 可选。确认改动时，重启后再打开侧栏和一条受影响任务。

<a name="开发"></a>

## 🧰 开发

从 [DEVELOPMENT.md](DEVELOPMENT.md)进入开发流程。版本号以 [CLI 脚本](skills/qoder-task-manager/scripts/qoder_sessions.py)为准，`SKILL.md` 声明和打包回退值同步检查。发布工作流从 `v*` 标签触发，运行测试、打包并发布 GitHub Release 和 SkillHub。

<a name="文档"></a>

## 📚 文档

| 想查什么 | 文档 |
| --- | --- |
| 完整命令、参数与使用约定 | [技能文档](skills/qoder-task-manager/SKILL.md) |
| Qoder 表结构、路径编码、验证查询 | [Qoder 存储](skills/qoder-task-manager/references/qoder-storage.md) |
| 批量重命名的分片与汇总 | [Agent 分片手册](skills/qoder-task-manager/references/subagent-playbook.md) |
| 先前的重命名与迁移记录 | [案例记录](skills/qoder-task-manager/references/cases.md) |
| 宿主目录、安装与常见问题 | [安装参考](skills/qoder-task-manager/references/install.md) |
| 版本变化与当前渠道 | [版本记录](skills/qoder-task-manager/CHANGELOG.md) · [发布说明](skills/qoder-task-manager/PUBLISHING.md) |
| 测试夹具及核验点 | [端到端测试](skills/qoder-task-manager/tests/test_qoder_sessions.py) |

<a name="环境要求"></a>

<a name="guide-13"></a>

## 💻 环境要求

Windows、Python 3.9+，已登录且产生过任务的 Qoder。默认会探测 Qoder 的 SQLite 数据库，常见位置是 `%APPDATA%\com.qoder.app.stable\main.sqlite`。读列表需要文件读取权限，写入、迁移、恢复还需要对应目录的写权限。

<a name="已知限制"></a>

## 🔎 已知限制

- 另一设备的影子任务可以在列表中检查，本工具拒绝改写。
- 工作区的内部标识可能是哈希或 UUID，迁移时优先复用目标已有值，新工作区退回 UUID。细节见[存储说明](skills/qoder-task-manager/references/qoder-storage.md)。
- 若数据目录对应外接盘或另一设备，体检可能发现不可达的路径。先检查路径再处理迁移。

<a name="发布"></a>

## 📤 发布

| 渠道 | 入口 |
| --- | --- |
| GitHub | [v1.7.2 发行版](https://github.com/HuaHua-Technophile/qoder-task-manager/releases/tag/v1.7.2)，含 `-dir` 与 `-root` 两种 ZIP |
| SkillHub | [技能详情](https://skillhub.cn/skills/user_3c4d2464/qoder-task-manager) |
| WorkBuddy 开放平台 | [发布控制台](https://open.workbuddy.cn/skill/all)，由维护者手动更新 `-dir` 包 |
| 其他目录或宿主 | 从 [GitHub 仓库](https://github.com/HuaHua-Technophile/qoder-task-manager)安装，渠道状态见[发布说明](skills/qoder-task-manager/PUBLISHING.md) |

v1.7.2 调整了发行包的技能元数据。改名、迁移和恢复行为沿用 1.7.1，差异可在[版本记录](skills/qoder-task-manager/CHANGELOG.md)核对。

<a name="license"></a>

## 📜 License

[MIT](LICENSE)
