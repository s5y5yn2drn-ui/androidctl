# 合入后的最终核对报告（main `884fbec`，第二稿）

这一份是自包含的：结论、依据、你的四项决定、要改的文档全文和改法都在这一个文件里。交给实施方时只给这一份就够。

- 核对对象：`origin/main` 的 `884fbec`，即旧主分支头 `7d5be70` 之后的 21 个提交。
- 对照物：第十轮候选 `69ce112` 和第十轮决定文件。
- 这不是第十一轮评审。只做了三件事：核对合入内容和第十轮候选的差量；看整理后的主分支有没有明显的严重问题；通读 README 和 skill 的全部文档。
- 第二稿相对第一稿的变化：写入了你的四项决定（1B、2A、3A、4A），内嵌了 README 全文、`AGENTS.md` 要加的一节、专题文件以后瘦身的清单和样稿。

## 1. 结论和你的决定

### 1.1 结论

1. **最终状态的代码没有发现严重问题。** 主分支比第十轮候选只多了收口清单里的内容，没有夹带别的改动。主机端在 Linux 上全量测试通过（2,154 通过，21 跳过），格式、静态检查、类型检查都通过，安装包能构建，11 份指引都打进了包。
2. **文档的总量没有膨胀，膨胀的是代码和 README。** skill 从 2 个文件 81.5 KB 变成 11 个文件 75.2 KB，首页减了一半。README 从 4.8 KB 涨到 9.0 KB。代码总行数从约 4.5 万涨到约 9.2 万。
3. **现在要动的文档只有两处**：README 换成精简稿（第 4 节），`AGENTS.md` 加一节文档规则（第 5 节）。skill 的内容这次不动。

### 1.2 你的决定

| 问题 | 你的决定 | 落到什么动作 |
| --- | --- | --- |
| 问-1 版本号 | **B**：保持 0.4.0 | 不加提交。发布前按 3.1 的清单确认一遍旧的 0.4.0 没有留在任何地方 |
| 问-2 中间提交不能运行 | **A**：保持现状 | 不改历史。以后二分时的做法见 3.2 |
| 问-3 README | **A**：用精简稿替换 | 第 4 节的全文整个替换 `README.md` |
| 问-4 skill 专题文件 | **A**：现在只定规则，下次有运行数据时一起瘦身 | 第 5 节的规则写进 `AGENTS.md`；第 6 节的清单留作以后用，这次不做 |

### 1.3 这次要做的事（给实施方）

只有文档，不动代码，不动 skill，不重建 APK。

1. 用第 4.3 节的全文替换仓库根目录的 `README.md`。
2. 把第 5.2 节的那一节加进 `AGENTS.md`，放在 "Testing Guidelines" 和 "Commit & Pull Request Guidelines" 之间。
3. 两处改动一个提交，标题建议 `docs(readme): return setup and overview to the reader`。
4. 验证：`task quality` 通过；README 和 skill 里的内部链接都还能点到（现在的 62 个我核过，全部有效）。
5. 第 6 节的内容这次**不做**，只是留档。

另外有一件和文档无关、发布前要做的事：让完整的 CI 工作流跑一次（见 3.3）。

## 2. 代码：收口差量的核对

主分支和 `69ce112` 的差量一共 21 个文件，约 1,300 行。我逐行读过，按第十轮决定文件第二节的 25 条对照：

| 清单 | 结果 |
| --- | --- |
| 文字 1–3（docs 仓库的三处） | **这里核不了**：docs 是另一个仓库，这次没有给我 |
| 文字 4–13 | 都做了，位置和决定文件一致 |
| 主机端 14（换屏、接管成功用紧凑摘要） | 做了，带测试，三条命令都覆盖 |
| 主机端 15（`.;` 标点） | 做了，四句都去了句号，五种来源各有一条测试 |
| 主机端 16（处理者字段为空值） | 做了，带测试 |
| 设备端 17（最后一刻撤销不给 `next=ime`） | 做了。提交那一步带错误就不给。"没找到合格新框时给 `next=ime`"的主路没变，另加了一条测试守住它 |
| 设备端 18（超时保留原因） | 做了，改的是前三处，第四处没动。读取中途到期仍报 `code=timeout`，后面附 `last read: …`；一次都没读完时只报超时 |
| 测试 19–25 | 七条都有 |

为测试开的口子：

- 接口 `UiActionAccess` 只有四个方法：读原节点、发动作、查当前输入焦点、采一次界面。和你定的"只包这四件事"一致。接口加默认实现共 106 行，测试 416 行，另有一个 33 行的平台类替身。
- 默认实现是把原来的代码搬过去。我对照旧代码逐段看过，有三处不是纯搬运，都不改变行为：
  - 动作参数从"先建好再传"改成"传一个函数，发之前才建"。原因是测试里建不出平台的参数对象。
  - "开始一次检查"从调用方挪进了读取函数里，通过回调交回。先后顺序没变。
  - 两个窗口检查函数从类里挪到了文件顶层，内容没变。
- 测试是从 `UiActions.act` 入口驱动的，走的是真实的 `fill` 流程和点击收尾，不是只测某个判断函数。这正是上一轮缺的东西。
- 清单第 24、25 条在三处等待上各做了一遍，共六条。清单之外多了三条：勾选时"建议整行"的两次读取各一条，主路保留 `next=ime` 一条。都在清单的意图之内。
- "撤销后不给 `next=ime`"两端都守住了：设备端断言回执里没有这个动作，主机端断言首行没有这段文字。

一点提醒：新加的平台类替身放在测试源码里，会对**所有**设备端 JVM 测试生效，它没有 `findFocus`、`refresh` 这些方法。这里没有 Android 构建环境，设备端测试我跑不了。如果收口之后跑过设备端全部测试并且通过，就没有问题。

## 3. 三件不是代码缺陷的事

### 3.1 版本号保持 0.4.0（你选了 B）

- 事实：`VERSION` 是 0.4.0。旧主分支头 `7d5be70` 的标题就是"准备 0.4.0"，那时的消息格式和现在完全不同。
- 主机和手机端靠版本号字符串是否相等来判断能不能连（`NetworkGateway.kt:66`、`transport.py:297`）。所以两个不同的"0.4.0"碰到一起时，握手会通过，之后的报错会很难看懂，不会是一句"版本不匹配"。
- 你选 B 的前提是旧的 0.4.0 没有留在任何地方。发布前建议照这张清单确认一遍：

| 要确认的 | 我看到的 | 还要你确认的 |
| --- | --- | --- |
| 有没有 0.4.0 的标签或发布 | 这个仓库的标签只到 `v0.3.0` | 上游仓库和 PyPI 我没有查 |
| 手机和模拟器上装的 APK | 不知道 | 凡是装过开发版 0.4.0 的设备，都重装发布版的 APK |
| 电脑上的主机端 | 不知道 | 凡是装过开发版的环境，先 `androidctl daemon stop`，再重装；导出过的 skill 目录删掉重新导出 |

- 这条清单其实对评审期间的每一个候选都成立（它们都叫 0.4.0），你和实施方应该已经习惯了。写在这里是因为发布之后，装错的人不再只是你们自己。

### 3.2 中间提交不能运行（你选了 A，保持现状）

- 事实：我把 21 个提交逐个导出，各做了一次"导入主机端包、收集测试、静态检查"。结果：

| 提交 | 结果 |
| --- | --- |
| `12eb94b`（第 1 个） | 通过 |
| `0449276`（第 2 个） | 能导入，有 4 个测试文件收集失败 |
| `42efecd` 到 `16ba400`（第 3 到第 20 个，共 18 个） | 主机端包有语法错误，不能导入（`protocol.py` 花括号没闭合，`app.py`、`ui_client.py` 语法无效） |
| `884fbec`（第 21 个） | 通过 |

- 设备端这里编译不了，没有查。
- 这 21 个提交的日期是 11 月 14 到 16 日，早于第十轮候选的 11 月 30 日。日期是整理时设的，不代表实际完成时间。
- 保持现状的后果和以后的做法：
  - 这一段历史当成一个整体看。能测的点只有三个：`7d5be70`（之前）、`12eb94b`、`884fbec`（之后）。
  - 以后用二分法找问题，碰到这一段就整段跳过：`git bisect skip 0449276^..16ba400`。
  - 不能按主题单独回退其中某一个提交。要退只能整段退。
- 可选：在 `AGENTS.md` 里留一句话说明这一段不能单独构建，省得以后的人自己踩一遍。加不加由你定，第 5.2 节的草稿里没有包含这句。

### 3.3 这个仓库没有 CI 记录（还没处理）

- 事实：这个仓库是一个公开的复刻，Actions 的运行记录是 0 条，`884fbec` 上没有任何检查结果。上游仓库不在我的权限范围内，看不了。
- 我这里补上的只有 Linux 加 Python 3.12 这一格。工作流里还有 macOS、Python 3.14、Windows 和 Android 这几格，这些我没有证据。
- 解决标准：发布前在上游或这个仓库里让完整的工作流跑一次，三个任务（POSIX 的三格、Windows、Android）都是绿的。

### 3.4 体量

| 目录 | 旧主分支 `7d5be70` | 现在 `884fbec` |
| --- | ---: | ---: |
| 主机端源码 | 24 个文件，8,008 行 | 29 个文件，11,793 行 |
| 主机端测试 | 42 个文件，16,775 行 | 58 个文件，28,148 行 |
| 设备端源码 | 69 个文件，10,781 行 | 119 个文件，21,375 行 |
| 设备端测试 | 32 个文件，4,622 行 | 78 个文件，19,255 行 |
| 契约样本 | 1,769 行 | 8,219 行 |
| skill | 3 个文件，1,254 行 | 12 个文件，1,354 行 |

- 产品代码从约 1.9 万行到约 3.3 万行，测试从约 2.1 万行到约 4.7 万行。
- 这些都是第四轮到第十轮评审过的内容，这次没有新增。可维护性的结论没有变：没有必须在发布前重构的地方。
- 两个单独值得知道的大文件：`android/app/src/test/resources/ref-repair-pools.json`（1.4 MB，一行）和 `contract/wire-contract.json`（352 KB）。前者每次克隆都要带着。

## 4. README：整个替换（你选了 A）

### 4.1 现在的问题

README 是给人看的，现在读起来像功能更新记录。21 个提交里有 14 个各往里加了一段。

| 位置（现在的 README） | 问题 | 精简稿里怎么处理 |
| --- | --- | --- |
| 第 13–18 行 | 产品介绍中间插了两段写给模型的规则（多条命令连着跑、全局选项的位置） | 删。skill 里已有：`SKILL.md:40-41`、`reference.md:24-28` |
| 第 37–41 行 | "环境要求"的 Android 一条里夹了后台屏的条件和 `wake` 的细节 | 删。后台屏的条件在 `displays.md:33-36`，`wake` 在 `actions.md:221-222` |
| 第 67–70 行 | 导出内容的说明提到 `reference.md` 和 `help` 的两种用法 | 压成一句 |
| 第 88–91 行 | Gateway 通知的四句细节 | 留两句 |
| 第 93–99 行 | 浏览器支持挂在"配对"下面 | 单列为第 4 步（可选），压成四句 |
| 第 101–113 行 | 通知命令、`select` 和 `type`、剪贴板，各一段 | 删。变成能力表里的三行 |
| 第 115–120 行 | 管理界面防截屏、多窗口读取 | 前者留一句，后者删（在 `observations.md:93-101`） |
| 第 154–170 行 | 两大段使用细则（`find`、等待标记、`--out`、`--raw`、区域截图） | 删。换成一句话加一张 8 行的能力表 |
| 第 172–175 行 | 指向 reference 和 SKILL 的一段 | 并进能力表前面那句话 |

"升级"和"开发"两节一个字没动。

命令示例改回了短写法（`androidctl snapshot`，不带 `--device DEVICE -s task`）。这是你看过第二稿之后提的。只配对了一台手机时短写法可以原样运行：设备会落到唯一配对的那台，会话名落到 `default`（`connection.md:5-7`）；旧主分支的 README 用的也是短写法。示例下面加了一句，说明 skill 会让 agent 带上 `--device` 和 `-s`，免得读者看到 agent 实际跑的命令更长时觉得对不上。skill 里的示例不动。

### 4.2 写这份稿子时守的规矩

- 只删、只挪，不加新的说法。稿子里每一句要么是原文，要么是原文的缩写。唯一的例外是命令示例改成短写法和它下面那一句说明（见 4.1 末尾）。
- 能力表里的命令名是从 `reference.md:9-20` 的表里抄的。
- 删掉的每一段，我都确认过 skill 里有对应的内容。唯一只在 README 里有的是 Gateway 通知，所以它留了下来。
- 结果：190 行、9.0 KB 变成 151 行、6.5 KB。把稿子放到仓库根目录后，全仓库 62 个内部链接我用脚本核过，都有效。没有测试断言 README 的内容。

一个原来就有、这次没有处理的情况：`pyproject.toml` 把 README 用作 PyPI 页面的说明，而 README 里指向 `skills/…` 的相对链接在 PyPI 页面上点不开。现在的 README 就是这样，精简稿没有让它变好或变坏。要不要改成完整网址由你定，稿子里没有改。

### 4.3 README 全文

下面两条分隔线之间的内容，整个替换 `README.md`。同一份文字也在 `review/proposals/README-proposed-884fbec.md`。

---

````markdown
# AndroidCtl

[![PyPI](https://img.shields.io/pypi/v/androidctl.svg)](https://pypi.org/project/androidctl/)
[![CI](https://github.com/Azure99/androidctl/actions/workflows/quality.yml/badge.svg)](https://github.com/Azure99/androidctl/actions/workflows/quality.yml)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**A Playwright-like CLI for Android automation, built for AI agents.**

AndroidCtl lets your agent operate apps on an Android phone or emulator. The agent
reads the screen as compact lines, acts on its elements, waits for results and takes
screenshots; it can also run shell scripts and transfer files.

Works with Claude Code, Codex, OpenCode and any other agent that can run shell
commands.

- **No root, no ADB for daily use.** The Android app runs through Shizuku and
  accepts connections over your network after a one-time pairing.
- **Built for agents.** Snapshots carry opaque refs such as `e583271406`. Commands
  report `done`, `failed`, `not sent` or `UNKNOWN`. Uncertain actions are never
  resent automatically.
- **Light on context.** Snapshots and screenshots are saved as files. Observation
  text normally prints with the result; above 64 KiB it prints a summary and saved
  path so the agent can search the full file.
- **Everything in one package.** `pip install androidctl` includes the CLI, the
  matching Android app and the agent skill.

## Requirements

- Python 3.12 or newer on Windows, macOS or Linux.
- Android 14 or newer on arm64-v8a or x86_64, main user.
- [Shizuku](https://shizuku.rikka.app/) started through ADB or wireless debugging.
  Root mode is not supported.
- A network route from the computer to the phone.

## Setup

### 1. Install

```sh
pip install androidctl
androidctl apk --out androidctl.apk
```

Install `androidctl.apk` on the phone, for example with `adb install androidctl.apk`.
It always matches the installed CLI; the two versions must be the same.

### 2. Install The Skill

Export the skill into the directory your agent loads skills from:

```sh
mkdir -p ~/.claude/skills
androidctl skill --out ~/.claude/skills/androidctl
```

That is the location for Claude Code. For Codex, use `~/.agents/skills` instead;
OpenCode reads both. The export contains `SKILL.md`, the agent's workflow, and one
Markdown file per topic. `androidctl help` lists the same topics offline.

### 3. Pair

Start Shizuku, open AndroidCtl, tap **Authorize Shizuku** and turn on **Gateway**.
When it shows **Listening** and **Executor attached**, tap **Show new pairing code**.
Give your agent the address and code, or pair yourself:

```sh
androidctl pair 192.168.1.20:18843 000042 --name phone
```

The first pairing trusts the certificate the phone presents, so pair on a network
you trust. For an emulator or a phone without a network route, use an
[ADB route](skills/androidctl/connection.md#device-setup-and-adb-route). After the
phone restarts, start Shizuku and turn on **Gateway** again.

While Gateway is on, its notification shows who controls the phone and what is
running. Turning Gateway off removes the notification; work already started may
continue.

### 4. Browser Pages (Optional)

To let the agent read pages in Chromium browsers, open **Browser support** in
AndroidCtl, tap **Accessibility settings** and enable **AndroidCtl browser support**.
If Android blocks the service as a restricted setting, allow restricted settings
in AndroidCtl's App info first. Other apps work without this service.

## Ask Your Agent

With the skill installed, ask for the result you want:

- "Open Settings on my phone and turn on dark mode."
- "Go through the sign-up flow in the Example app and take a screenshot of each
  screen."
- "Copy the newest file in /sdcard/Download on my phone to this folder."

If your agent does not support skills, start with: "Use androidctl to control my
phone. First run `androidctl skill --out androidctl-skill` and read its SKILL.md."

To run several agents, start each one with its own session and device:

```sh
ANDROIDCTL_DEVICE=phone ANDROIDCTL_SESSION=checkout claude
```

A phone serves one session at a time, so agents on different phones run in
parallel and agents sharing a phone take turns.

## What Your Agent Runs

```sh
androidctl session open
androidctl snapshot
androidctl find "Destination"
androidctl click REF
androidctl wait --role text --name "Expected page heading"
androidctl session close
```

The agent chooses each command after reading the previous result. With one paired
phone these commands work as written; the skill has the agent add `--device` and
`-s` so that separate tasks stay apart. The [SKILL](skills/androidctl/SKILL.md)
gives it the task loop; each topic below is a file in the exported skill and an
`androidctl help TOPIC` page.

| The agent can | Commands | Topic |
| --- | --- | --- |
| Read the screen | snapshot, find, locate, wait | [observations](skills/androidctl/observations.md) |
| Act on elements and navigate | click, fill, check, scroll, scroll-until, open, back | [actions](skills/androidctl/actions.md) |
| Enter text and keys | type, key, ime, select | [input](skills/androidctl/input.md) |
| Use screenshots and coordinates | screenshot, tap, swipe, drag, pinch | [images](skills/androidctl/images.md) |
| Read notifications | notifications list/get | [notifications](skills/androidctl/notifications.md) |
| Read and write the clipboard | clipboard get/set/clear | [clipboard](skills/androidctl/clipboard.md) |
| Work on a separate display | session open --display virtual | [displays](skills/androidctl/displays.md) |
| Run scripts and move files | shell, push, pull, job | [jobs-files](skills/androidctl/jobs-files.md) |

AndroidCtl's own management screen is hidden from screenshots, recordings and
screen sharing, and the agent cannot read or operate it.

## Upgrading

- Finish active work, then run `androidctl daemon stop` before replacing the
  Python package, even with the same version.
- Finish device work before installing a new app version. Before reinstalling the
  same version, tap **Stop idle executor**.
- Delete the exported skill directory and run `androidctl skill --out` again so
  the instructions match the new version.

## Development

See [Repository Guidelines](AGENTS.md#build-test-and-development-commands) for
environment setup and quality checks, and [Release Operations](tools/release/README.md)
for signing, local candidates and manual publishing.
````

---

## 5. 文档规则：写进 `AGENTS.md`（你选了 4A）

### 5.1 为什么要有规则

- README 这次的问题是"每个功能提交各加一段"攒出来的。不立规则，下一批功能还会这样。
- skill 的首页是真正起作用的一份：16 次正式运行里有 10 次模型只读了首页。它每多一句，所有任务都多付一次钱。
- 专题文件写得像规格书，有一部分是十轮评审造成的：每轮发现一个"指引没写清"，解决办法都是加一句。我的评审也在其中。

### 5.2 要加的一节

放在 `AGENTS.md` 的 "Testing Guidelines" 和 "Commit & Pull Request Guidelines" 之间：

````markdown
## Documentation Guidelines

`README.md` is for people installing and trying AndroidCtl. A feature commit does
not add a README paragraph; at most it adds or edits one row of the capability table.

`skills/androidctl/SKILL.md` is the only file most agents read. Keep it within its
current 151 lines: a new sentence replaces an existing one. Put there only what
prevents a wasted or unsafe command.

Topic files under `skills/androidctl` say what the caller should do, how to read
a receipt field, and when to stop and ask the user. Internal admission conditions
and the limits of a guarantee belong in the internal docs repository.
````

三条规则各自针对的事：

| 规则 | 针对什么 | 怎么检查 |
| --- | --- | --- |
| README 不随功能加段落 | 4.1 表里那种一段一段的堆积 | 评审提交时看 README 的差量是不是只动了表 |
| 首页不超过 151 行 | 首页是每个任务都要读的 | 数行数。以后想自动化，可以加一条断言行数的测试；这次不加 |
| 专题文件只写三类话 | 第 6 节列的那类"讲内部判定条件"的段落 | 评审时问一句：模型读完这句能照着做什么 |

## 6. skill 以后瘦身的清单（这次不做，留档）

### 6.1 现状

- 首页 `SKILL.md`：151 行，约 1,100 个词，比旧版短一半。结构是对的，现在的措辞经过了 16 次正式运行的检验。**不重写。**
- 十个专题文件：共 1,202 行。问题不在长度，在写法：很多句子在讲工具内部怎么判断、不保证什么，模型读了没有可以照做的动作。我按行粗标了一遍，这类内容约占五分之一。这是粗估，不是精确数。
- 16 次运行里专题文件被读到的次数：`actions.md` 5 次，`displays.md` 2 次，`input.md` 1 次，`observations.md` 和 `clipboard.md` 0 次。所以它们的成本只在被读到时才发生，不急。

### 6.2 什么时候做、怎么做

- 时机：下一次有正式运行数据的时候（例如真机阶段，或下一批功能做完之后），和那一批一起做。
- 做法：按下面的清单逐段处理，每段三选一：压成一两句、搬到 docs 仓库、原样保留。做完之后重跑 3 到 4 题，和这次的运行对比命令数和读指引的情况。
- 目标：专题文件合计减掉约五分之一，首页行数不增。

### 6.3 清单

| 位置 | 现在讲的是什么 | 建议 |
| --- | --- | --- |
| `actions.md:163-173` | 自动补发提交要满足的全部条件 | 压成两句（样稿见 6.4 甲），条件搬到 docs。这一段第十轮就列进了"合入后压缩" |
| `actions.md:181-188` | 读回、聚焦确认、补发各自用哪一段时间预算 | 压成一句（样稿见 6.4 乙） |
| `actions.md:208-217` | 启动之后怎样才算确认落到了目标屏 | 压成两句（样稿见 6.4 丙） |
| `actions.md:9-25` | 引用失效后怎样自动修复、什么时候不修 | 17 行压到 6 行左右：保留"拒绝时可能附一棵新树，先读它，被拒的引用没有在新树里验证过" |
| `displays.md:58-67` | 启动确认和任务移动的内部判定顺序 | 保留 `unexpectedTaskMove` 那一句的做法（已发生、别重复、告诉用户），其余搬到 docs |
| `displays.md:98-106` | 哪些情况会直接销毁后台屏 | 和 `SKILL.md:32-33` 重复了一半，留一处 |
| `displays.md:113-124` | 清理失败之后内部各状态的含义 | 保留"查 `status`、再 `session close`、不行就请用户点 Stop idle executor"，其余搬到 docs |
| `displays.md:12` 和 `connection.md:92` | 不带 `--display` 的 `open` 跟随已有会话 | 同一句写了两遍，留一处 |
| `images.md:139-152` | 手势事件发给谁、中途失败怎么清理 | 保留"没确认的事件之后不会再发新的、已发生的撤不回"，其余搬到 docs |
| `images.md:98-104` | 自动保存目录的容量、回收和权限修复 | 保留"要长期留的文件拷到别处"，其余搬到 docs |
| `input.md:62-72` | 按键的接收方条件和抬起清理 | 保留"带引用时目标必须已有焦点"和"结果未知后输入可能晚到"，其余搬到 docs |
| `jobs-files.md:89-96` | 发布保证不覆盖哪些并发情况 | 整节搬到 docs |
| `jobs-files.md:77-87` | 传输各状态字段的内部含义 | 保留"`stopRequested` 不等于完成"和"按原任务号查"，其余搬到 docs |
| `clipboard.md:20-30` | 空剪贴板靠哪些事实判定、写入的内部流程 | 保留"读不到不等于空"和"结果未知后不要自动重写"，其余搬到 docs |
| `connection.md:113-128` | 工作进程重启、强制退出、证书续期的细节 | 保留"重启后旧会话和引用都没了，重新 `session open`"和"恢复不了就请用户点 Refresh status"，其余搬到 docs |
| `observations.md:145-152` | 哪些命令的第一棵树可以用整个请求预算 | 搬到 docs |
| `observations.md:179-183` | `--screen-change` 的基线条件 | 压成一句："重新打开会话之后先做一次 `snapshot` 再用它" |

首页有三处以后可以一起看，这次同样不动：

| 位置 | 情况 | 说明 |
| --- | --- | --- |
| `SKILL.md:25-34` | 后台屏占了 10 行，而多数任务用主屏 | 其中接管和到期的两处半句是第十轮收口时按你的决定加的。要压就得有运行数据说明压了不出事 |
| `SKILL.md:42-43` | "等原进程结束、保留全部输出、PowerShell 要存退出码" | 针对某一种运行环境 |
| `SKILL.md:67-68` | "编辑器离开编辑模式可能自动保存" | 从单个应用学来的经验，放在首页偏重 |

### 6.4 三段样稿

这些是以后做的时候可以直接拿来改的起点，不是这次要用的。

**甲、`actions.md:163-173`（自动补发提交）**，现在 11 行，样稿 4 行：

````markdown
With `--submit`, if the original field can no longer be read after an accepted
write, AndroidCtl may submit once through the IME action of the field that now
holds input focus and exactly the requested text. The receipt names that field as
`submitTarget=REF`. This route never uses Enter.
````

**乙、`actions.md:181-188`（时间预算）**，现在 8 行，样稿 3 行：

````markdown
`--settle` never extends the request budget and does not authorize refilling;
a larger value only allows a delayed value to be read. For done with nonzero
exit, also read the top-level cleanup reason.
````

**丙、`actions.md:208-217`（启动确认）**，现在 10 行，样稿 5 行：

````markdown
Resolution must yield a concrete handler; a chooser/unknown handler is not sent.
A launch stays UNKNOWN until the target App, or a system permission prompt over
it, is confirmed visible on the target display. Do not relaunch just to confirm it.
For virtual task reuse, migration and `unexpectedTaskMove`,
follow [display task protection](displays.md#task-movement-and-destruction).
````

### 6.5 其余文档

- `AGENTS.md`：这一批只加了一句"新原因码要登记"，契约导出命令从 PowerShell 写法改成了通用的任务命令。没有问题。
- `contract/README.md`：77 行，用大段文字描述每一类样本由哪个测试怎么比对。这类文字和测试代码重复，测试一改就过时。不急，将来可以压成一张"样本分区、谁产生、谁校验"的表。
- `tools/release/README.md`：没有变。
- 一个小的不一致：README 里的示例引用是 `e583271406`（九位数），skill 里的示例都是 `e15`。不影响使用。

## 7. 没有核到的

- 设备端：没有 Android 构建环境，设备端的编译和 JVM 测试都没有跑，结论只来自读源码。
- docs 仓库：清单第 1–3 条和"合入时删那一段说明"核不了。
- 收口交回的那一页我没有看到。所以两次冒烟、剪贴板写回原文的补走、偏离清单、对失败归类表的表态、真机阶段的结果，我都不知道。
- Windows、macOS、Python 3.14 上的测试结果没有证据。
- 中间提交只查了主机端能不能导入和收集测试，没有逐个跑全量测试。
- 上游仓库和 PyPI 上有没有 0.4.0，我没有查。
- 这份报告没有再派人复核。里面的数字都是我直接用命令量的。

## 8. 我做了什么

- 取回 `origin/main`，和 `69ce112` 做整树比较，逐行读了差量。
- 在 `884fbec` 上跑了主机端全量测试、`ruff` 检查和格式检查、`mypy`，构建了安装包并列出里面的指引文件。
- 把 21 个提交逐个导出，各做一次导入、测试收集和静态检查。
- 通读了 `README.md`、`SKILL.md` 和十个专题文件、`contract/README.md`、`AGENTS.md` 的差量，用脚本核了内部链接；把 README 精简稿放到仓库根目录后又核了一遍。
- 查了这个仓库的 Actions 运行记录和标签。
- 没有改主分支，没有开 PR。
