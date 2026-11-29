# 子评审 153：主机端（Python）代码质量与长期可维护性

对象：`androidctl/src/androidctl/`，版本 `89c9675`（`S/r9/prod`），对照基线 `7d5be70`。全程只读；试验都在 `S/agents18/153/` 的副本上做。脚本：`tally.py`（两轮运行的结果词×退出码统计）、`funclen.py`（函数长度）、`dead.py`（无引用名字粗筛）、`codes.py`（主机端原因码清单）、`plug/linecov.py` + `uncov.py`（用 Python 3.12 `sys.monitoring` 自制的行覆盖，跑了 24 个 UI 相关测试文件，1,483 通过、13 跳过）。

## 结论（先看这里）

主机端总体质量**好于设备端，也好于它的行数给人的印象**：基本没有死代码（自制覆盖下 UI 四个文件 3,400 多个可执行行只有 85 行没走到，抽查都是可以从命令行触发、只是没有测试的参数错误）；没有任何"兼容旧协议/旧字段"的分支；`noqa` 只有 2 处，`type: ignore` 为 0，mypy 是严格配置；守护进程、配对、文件和作业这几块从基线以来几乎没动过，结构清楚。候选的增长集中在 UI 链路（`ui_commands`、`ui_client`、`ui_output`、`ui_view` 共 +4,600 行）。这里的主要问题不是重复，而是**"某个命令有什么特殊"的知识按命令名字符串散在五个文件里**（`ui_commands`、`ui_client` 里 40 处、`ui_output` 里 23 处、`app.main` 里 3 处、`protocol.READ_ONLY_COMMANDS`）。

最值得做的几件事：
1. **甲**：配合用户已定的首行清理（第 4、5 项），把首行的"按命令、按结果取字段"收成显式的两张表，并顺手修掉 `launch_facts` 对所有命令无条件套用 `open` 字段表的写法（`ui_output.py:296-320`）。
2. **甲**：`ui_output.reason_facts` 里 code/argument/subject/stage 的循环是 `Output.error_fields` 的复制，第八轮就指出过，到现在还没改（`ui_output.py:229-235`）。
3. **甲**：把"回复丢了就报 UNKNOWN，其他错误报 not sent"这条规则收成一个函数。它现在写了 4 份，第 5 份是手写的（`app.py:437-442`、`ui_client.py:175-180`、`job_commands.py:378-383`、`:441-446`、`coordinator.py:196-206`）。
4. **乙（推荐不动）**："完成但退出码不是 0"。在 1,805 条真实命令里一次都没出现；简化需要两端、契约样本和指引一起改，收益小于代价。
5. **乙（推荐不动）**：`shell`、`push`、`pull`、`job` 在两轮运行里一共用了 0 次，但它们是基线就有的核心能力，三轮几乎没改过，不建议发版前删。

---

## 1. 分层和调用图

一条 UI 命令（例如 `androidctl click e15`）的路径：

```
命令行进程
  app.main ──Typer 解析──> ui_commands.register 里的闭包（选项 → args 字典 + View）
     │                         返回 UiInvocation(command, args, view)
     ▼
  UiCommand.invoke_command / deliver_invocation        （ui_commands.py:27-69）
     ▼
  ui_client.execute
     ├─ prepare_ui：跨命令和逐命令的参数检查、生成 wire_args、invocation  （不连接）
     ├─ UiClient.request：加 requested 摘要、映射 TransportFailure/Fault
     │     └─ LocalCall.call ──WSS(127.0.0.1)──>  守护进程
     ├─ UiClient.attachments / blob：分块读回树和图片（ui.read）
     ├─ find 的"缓存样本零命中 → 再采一次"
     └─ deliver：render_observation（ui_view）→ save_delivery（history/user_files）
                 → finish_delivery_result（把交付缺失并入结果和退出码）
  print_delivery → ui_output.result_line（首行）+ 正文；退出码 = Result.exit_code()

守护进程（daemon.run，空闲 300 秒退出）
  LocalServer.handle（每连接 60 秒空闲；校验 budgetMs、版本头、凭据）
     ▼
  Coordinator.dispatch → run → remote
     ▼
  Device.request / exchange（每台设备两条连接：query 和 mutation，各一把锁）
     ▼
  transport.Peer.request ──WSS + 双向证书──> 设备上的 App
```

每层管的事：

| 层 | 职责 | 评价 |
| --- | --- | --- |
| `app.py` | 非 UI 命令（配对、设备、会话、守护进程、技能导出）、全局选项、Typer 错误转成结果 | 清楚。`main` 里有三处按命令名补用法提示（`app.py:1088-1118`），属于"命令知识外溢"的一处 |
| `ui_commands.py` | 选项声明和就近的参数检查 | 已经用 `Annotated` 别名、`add_action`、`add_global`、`run_action` 收过一遍样板，见第 2 节 |
| `ui_client.py` | 请求准备、执行、交付 | 四个阶段边界清楚，但放在一个文件里；逐命令的检查一半在这里 |
| `local_call.py` | 找到或拉起守护进程、绑定设备 | 清楚 |
| `local_server.py` / `coordinator.py` | 守护进程入口、按方法分派、配对和设备记录 | 清楚，基线代码 |
| `transport.py` | 两种对端（本地、设备）共用的请求/回复和占用规则 | 清楚，见第 7 节 |
| `ui_view.py` | 稀疏树投影、`find` 筛选、界面树打印 | 一个算法一块，函数长但不重复 |
| `ui_output.py` | UI 首行 | 见第 3 节 |

**没有"只是原样转发"的层。** 最薄的是 `UiClient.call`（一行转给 `LocalCall.call`），可以去掉，但只省 3 行，不值得单独做。

**命令行进程和守护进程的分工。** 命令行进程是无状态的：每次解析参数、连守护进程、拿结果、渲染、写文件（快照和截图历史在工作目录，`history.py`）。守护进程只持有：配对记录的内存副本（`Device._record`）、每台设备两条长连接（45 秒不用就关，`coordinator.py:38`）、本地文件传输任务（`FileJobs`）、正在跑的请求集合（`tasks`）、一个串行文件 I/O 槽（`io_lock`/`io_task`）、正在改配对的设备集合（`changing`）。会话和界面状态在设备上，不在主机。

## 2. `ui_commands.py`（1,755 行）的样板

现状：`register()` 一个函数 1,325 行，里面是 40 多个闭包命令。重复的样板有三类：

- 范围四件套（`--in`、`--window`、`--windows`、`--all-windows`）出现 14 次，每次 4 行参数加一次 `scope(...)` 调用。
- 观察四件套（`--timeout`、`--settle`、`--screenshot`、`--no-print`）出现 20 次。
- `return run_action(command, args, timeout, settle_ms, screenshot, no_print,)` 17 处，因为尾逗号被格式化成每处 8 行，共 151 行。

能不能用一张表或一个装饰器收掉？

- **装饰器（运行时拼接函数签名）不建议做。** Typer 的 `--help` 里选项顺序由参数顺序决定。现在 `click` 的顺序是"REF、选择器、范围、`--touch`、观察四件套"，装饰器把公共参数统一插到末尾或开头都会改顺序，这是调用者看得见的帮助文字。再加上签名拼接会让 mypy 和读代码的人都看不出一个命令到底有哪些参数。省下的大约 150 到 200 行，换来的是一层魔法。
- **只做格式上的收缩可以，但收益仅是行数。** 去掉 17 处 `run_action(...)` 的尾逗号，让每处变成 1 到 2 行，大约省 110 行，`--help` 和行为都不变（调用表达式不影响帮助文字）。说不出比"短一些"更多的收益，排在最后，做不做都行。

**怎么保证 `--help` 逐字不变。** 现有测试没有对任何命令的 `--help` 做整段逐字比对，只断言子串（`test_cli_arguments.py:195-215`、`:656-686`）。所以凡是动 `ui_commands.py` 结构的改动，都应该先把全部叶命令的 `--help`（固定 `terminal_width=160`）导出成文件，改完再导一次逐字节比对。脚本大约 20 行，用 `typer.testing.CliRunner` 遍历 `app` 的命令树即可。

**真正的问题是检查分了两处。** 一个命令自己的参数检查，一部分写在 `ui_commands.py` 的闭包里，另一部分写在 `ui_client.prepare_ui`（197 行）里：`screenshot` 的区域和 REF、`range` 的 Float 值、`action`/`reveal` 必须带 REF、`--touch` 只能配 REF。另外 `--raw` 的冲突检查写在通用的 `UiCommand.invoke_command` 里（`ui_commands.py:28-55`），而只有 `snapshot` 有 `--raw`。我在副本上逐条从命令行触发了这些分支（`action e1`、`snapshot --image-format png`、`screenshot --region 0 0 10 10 --image ''`、`click --touch --name x` 等），它们都能触发，不是死代码。合并可以让"一个命令的规则只在一个地方"，但多个参数同时出错时先报哪一条会变（这是调用者看得见的），而且收益主要是好找，所以放在丙类（见第 10 节 丙-1）。

## 3. 首行（`ui_output.py`）和界面树打印（`ui_view.py`）

### 首行现在是怎么拼出来的

`result_line`（`ui_output.py:105-208`）按固定顺序依次调用大约 25 个"事实函数"，把结果用 `; ` 连起来。其中通用的（例如 `change_summary`、`observation_facts`、`value_facts`、`completeness_facts`、`image_facts`、`delivery_problem_facts`、`unknown_facts`）按数据里有没有字段决定输出；按命令的特例有 23 处 `command == / in` 判断。字段取舍规则分散在：

- `COMMAND_FIELDS`（`:38-75`）：6 类命令的字段顺序；
- `SUCCESS_FIELDS`（`:77-80`）：done 时从上表里再筛一遍（只有 `select` 和 `open` 有）；
- `scroll-until` 找到目标时的特例写了两处：`result_line:167-178` 重写 `match=`，`scroll_search_facts:338-352` 加 `direction=` 和 `container=`；
- `declared_field_facts` 的调用点在 5 个不同位置（剪贴板、`select`、`open`（在 `launch_facts` 里）、`wait`、`scroll-until`、通知读取），所以表里的字段在首行的位置由调用点决定，而不是由表决定。

### 甲-1：配合首行清理，把"按结果取字段"写成显式的两列表

- 位置：`ui_output.py:38-103`、`:167-178`、`:296-320`、`:335-357`。
- 现状：done 时的字段是"全集减去过滤"（`SUCCESS_FIELDS` 是子集过滤），`scroll-until` 找到时另走特例代码。用户刚定的第 4 项（`open --url` 完成且没给包名时写出处理者包名）和第 5 项（`scroll-until` 找到时只留步数和完整度；`open` 完成时去掉 `permissionPromptError`）正好都落在这几处。照现在的写法，实施方会再加两三个条件分支。
- 建议：把 `COMMAND_FIELDS` 改成每个命令两列：`{"done": (...), "other": (...)}`，删掉 `SUCCESS_FIELDS`；`scroll-until` 找到时的 `direction`、`container`、`match=` 收窄这些特例，按第 5 项的裁决直接删掉，剩下的放进 `done` 列。调用点（字段在首行里的位置）不动。
- 收益：首行清理这件事从"改条件代码"变成"改表项"；以后加减某个命令的首行字段只改一行；`scroll-until` 的特例从两个函数变成零个。估计净删 20 到 30 行。
- 风险：字段顺序必须和现在一致。保护它的是 `test_result_output.py`（1,784 行，经 `parse_result_line` 逐字段断言）和 `test_ui_receipts.py`。第 4、5 项本来就要改这些测试。
- 工作量：小到中（和第 4、5 项一起做，增量约一小时）。
- 验证：跑现有测试即可。
- **为什么不做成"所有命令、所有字段一张总表"**：首行的大半内容来自通用事实函数（变化摘要、观察、图片、交付问题），它们不属于某个命令，硬塞进表里会让每个命令都要列一遍通用字段，并且会改变字段顺序（看得见）。第八轮报告也指出，字段表只对 6 类命令有用，后续改动大多没走它。最小切法就是上面这样：只把已经是表的部分变得完整，不扩大表的范围。

### 甲-2：`launch_facts` 对所有命令套用 `open` 的字段表

- 位置：`ui_output.py:306`。`parts.extend(declared_field_facts(result, "open"))` 没有判断 `command == "open"`。所以任何命令的数据里只要出现 `landing`、`handler`、`preflight`、`taskMovement` 等字段，就会印进首行。
- 依据：设备端只有 `ActivityLaunch.kt` 产生这些字段，它只被 `SystemActions.kt:188-190` 的 `open` 用到，所以**今天**不会泄漏，加判断不改行为。
- 建议：加上 `if command == "open"`（或者在甲-1 里自然消掉）。
- 收益：避免以后别的命令加了同名字段时首行无声多出字段。1 行。
- 风险：无。工作量：小。验证：现有测试。

### 甲-3：`reason_facts` 复制了 `Output.error_fields`

- 位置：`ui_output.py:229-235` 与 `output.py:71-79`，两段逐行相同（`code=`，再依次 `argument`、`subject`、`stage`）。第八轮报告（130 号第 4 节表格）就指出过，`app.py` 已经改成调用共享函数，UI 这边一直没改。
- 建议：把 `error_fields` 改成模块级函数（它没用到 `self`），两边都调用。
- 收益：首行错误字段的格式只剩一处。约 −6 行。
- 风险：无（两段输出完全相同）。工作量：小。验证：现有测试。

### `ui_view.py`（977 行）

结构是一条直线：`project`（稀疏树 → `ProjectionNode`，`attributes` 决定每个节点印哪些属性）→ `find`/`matched_nodes`（筛选）→ `reading_view`（按 `--depth`、`--interactive`、`--context`、`--max-chars` 裁剪并生成省略记录）→ `render`/`header`。没有发现两处做同一件事。`reading_view` 164 行，实际是三个步骤（选节点、生成带省略的投影、按字符预算截断），拆成三个函数只是移动代码，放丙类。

一处值得记下的**两端各写一份**：`PARAMETERIZED_ACTIONS`、`ORDINARY_VIEW_ACTIONS`（`ui_view.py:40-54`）和设备端 `NodeActions.kt:11-34` 是同一组动作 ID。好在 `is_target` 有共享契约样本对拍（`test_wire_contract.py:573`），改一端会被测出来。这处不用动。`is_target` 里两个裸数字 `16908349`、`16908342`（`ui_view.py:177-179`）可以换成具名常量，但收益太小，不单列。

## 4. "完成但退出码不是 0"（冻结块之一）——乙-1

**它是什么。** 结果词说明主操作怎么样，退出码概括整条命令。默认映射是 done→0、failed→1、not sent→2、UNKNOWN→3、still running→4（`protocol.py:69-81`）。下面三种情况会覆盖默认值：

1. **显式写退出码 3**（`set_exit(UNCERTAIN_EXIT)`）：附带的清理或持久化结果不确定。主机端 11 处：旧连接关闭失败（`coordinator.py:56-58`）、凭据已激活但最终文件同步失败（`:390`）、地址或证书已更新但同步失败（`:678`）、设备选择已保存但同步失败（`:749`）、文件任务清理失败（`file_jobs.py:136`、`:568`）、本地连接关闭失败（`protocol.py:83-85`）、守护进程停止确认锁关闭失败（`local_call.py:282`）、工作区默认值保存同步失败（`workspace.py:54`）。设备端 6 个文件：`AutomationCleanup.kt:79`、`BorrowedPaste.kt:348-349`（恢复剪贴板失败→1，未知→3）、`ShellProtocol.kt:156,166`、`TargetManagement.kt:289,292`、`NotificationProjection.kt:262`（not sent 配 3）。
2. **显式写退出码 1**：要求的观察正文、图片或正文文件没交付出来（`ui_client.py:1108-1119`）。
3. **交付错误**：输出写失败时，把算出来的 0 改成 1，已有的非 0 不变（`protocol.py:81`）。

所以可能出现的组合是：done×{0,1,3}、failed×{1,3}、not sent×{2,3}、UNKNOWN×3、still running×{4,3}。

**实际用到的。** 用 `S/agents18/153/tally.py` 统计两轮 70 个运行目录（含重试和基线目录）共 1,805 条命令：done×0 1,710；UNKNOWN×3 26；not sent×2 20；failed×1 8；没有结果行的 41 条（`--help`、Typer 用法错误、空输出）。**偏离对角线的组合一次都没有出现**，包括 done×1 和 done×3。

**问题：要不要把规则简化成一句话？**

- A. 不动。规则保持"退出码默认由结果词决定；附带问题可以把 done 变成 1 或 3"。好处：零改动，不碰两端和契约样本。代价：指引里要继续解释这套组合（`reference.md` 结果和预算一节的第二段、`input.md:62`、`actions.md:170`、`displays.md:110`、`jobs-files.md:79`）。
- B. 退出码只由结果词决定。把 done 附带的问题只留在字段里（`cleanupError`、`deliveryError` 等），退出码一律是 0。好处：一句话说清，`set_exit` 和 `exit` 字段可以整体删掉（主机端约 11 处、设备端约 6 处、`Result.exit` 字段、契约样本 6 处）。代价：调用方只看退出码时会漏掉"清理没确认"和"要求的截图没拿到"，而指引恰恰让调用方看退出码（`SKILL.md:39`"exits nonzero, stop the remaining commands"）。会改变的情形：上面第 1、2、3 类里所有 done 的情形，以及借用粘贴恢复失败。
- C. 合并成两档：done 带任何附带问题都给 3，不再区分 1 和 3。好处：指引里"exit 1 还是 exit 3"的区分可以删掉，调用方的动作本来就一样（都是"不要重复、先查"）。代价：要改 `ui_client.py:1119`、`protocol.py:81`、`BorrowedPaste.kt:348` 和对应样本、测试；会改变"要求的观察没交付"和"恢复剪贴板失败"这两类的退出码（1→3）。
- **推荐 A。** 这套组合在真实运行里没出现过，说明它不会给调用方添乱；B 会丢掉有用的信号；C 的收益只是指引里少一两句话，却要两端一起改、要补契约样本。如果用户想压缩指引，C 是代价最小的简化。

## 5. 主机端怎么处理原因码

主机端按具体原因码分支的地方一共 8 处，只有 1 处读的是设备端的原因码：

| 位置 | 原因码 | 做什么 |
| --- | --- | --- |
| `app.py:996`、`:1017` | `daemonStopped` | `daemon status`/`daemon stop` 时把"没有守护进程"当成正常回答 |
| `coordinator.py:298` | `deviceNotFound` | 配对发现时把"本地没有记录"转成新配对 |
| `file_jobs.py:417` | `publishUnsupported` | 平台不支持原子替换时换另一种发布方式 |
| `file_jobs.py:542` | `temporaryCleanup` | 临时文件清理失败时保留清理错误 |
| `private_files.py:227` | `privatePermissions` | 修复已有目录的权限 |
| `transport.py:293` | `protocolMismatch` | 握手时版本不符 |
| `ui_output.py:439` | `unexpectedTaskMove`（设备端） | UNKNOWN 首行换一句专门的解释 |

主机端自己产生 55 个原因码（`S/agents18/153/codes.py`），全部登记在码表里；其中 20 个与设备端同名（`arguments`、`timeout`、`busy`、`stale`、`fileExists`、`hash`、`offset` 等）。抽查后，同名的含义一致（例如 `stale`：主机对缓存样本做的 REF 检查 `ui_view.py:348-349`，与设备端 `UiBackend.kt:279` 文字也相同），没有"同名不同义"。码表里唯一在两端都找不到字面量的 `connectionFailed`，是 `transport.py:84` 的条件表达式产生的，不是死条目。

结论：主机端几乎不解释设备端原因码，这是好的设计，**不动**。一处小的不一致（可见，不单列成问题）：`shell --script-file` 的 64 KiB、UTF-8、NUL 三种错误已经改成 `code=arguments, argument=scriptFile`（`job_commands.py:80-101`），但"文件读不出来"仍然是 `code=scriptFile`（`:79`）。如果码表那边的评审决定收敛码表，可以顺手统一。

## 6. 文件和作业（`file_jobs`、`job_commands`、`user_files`、`private_files`，2,264 行）——乙-2

**能力。** `push`/`pull`：原子地把文件发布到设备或主机（先写临时文件，校验哈希后替换，可选 `--replace`）；`shell`：在设备上以 shell 身份跑一段非交互脚本，可以 `--background`；`job get/cancel/output`：查询、取消、取回后台任务的输出。传输在守护进程里作为本地任务跑（`FileJobs`），超过 `--wait` 时返回 still running（退出码 4）。

**用了几次。** 1,805 条命令里 `shell`、`push`、`pull`、`job` 都是 **0 次**（`tally.py` 的命令清单）。这批任务都是界面任务，所以只能说明这批任务没用到。

**是不是做得过重。** 这四个文件基本是基线代码：从 `7d5be70` 到现在 `file_jobs.py` 只改了 15 行，`user_files.py` 11 行，`private_files.py` 29 行；`job_commands.py` 改了 322 行，多为报错文字和交付错误的保留。它们三轮没有增长，覆盖的是替代 `adb shell/push/pull` 的基本需求，Windows 上的原子替换（`replace_shared`）和权限修复看起来繁琐，但都是平台差异逼出来的。

**问题：发版前要不要砍文件和作业？**

- A. 不动。好处：零风险，保住 Playwright 式工具该有的"跑命令、搬文件"。代价：2,300 行主机代码加设备端对应部分继续维护，但它们是稳定的。
- B. 只砍后台作业（`shell --background`、`job` 命令组、still running）。好处：少一个结果词和退出码 4、少一组命令。代价：长任务只能前台等，最长 10 分钟；设备端的 helper 任务管理也要跟着改，需要设备验证。
- C. 整块删掉，让用户用 `adb`。好处：主机端约 −2,000 行，测试约 −5,000 行。代价：失去"不用 ADB"这个卖点（`shell --help` 第一句就是"no ADB executable is used"）。
- **推荐 A。** 第八轮报告也把作业和文件列为"不该动"。这次没有新的依据推翻它：这块代码不长、不乱，也不是候选造成的增长。

## 7. 状态和并发

- **守护进程生命周期**（`daemon.py:36-128`）：一把生命周期锁（`daemon.lock`）保证只有一个实例；发布 `daemon.json`（端点、凭据、版本），每秒检查一次是否空闲，连续 300 秒没有工作、没有连接就退出；退出时按"删描述文件 → 停服务 → 关协调器 → 写 `stopped` 状态 → 放锁"的顺序收尾。命令行进程拉起守护进程后轮询描述文件，最多等 10 秒（`local_call.py:114-185`）。顺序清楚。
- **多个命令行进程同时调用**：守护进程对每台设备维持 `query` 和 `mutation` 两条连接（`coordinator.py:116`），每条连接一把锁、一次只送一个请求。别的会话占着连接时直接报 `connectionBusy`，并说明占用者和它剩余的时限（`transport.py:146-165`）；同一会话或查询类请求排队等待（`wait_for_owner`）。`daemon.stop` 在两层各查一次是否忙：连接层看还有没有别的连接（`local_server.py:138-143`），协调器层看还有没有工作（`coordinator.py:693-697`）。两处查的是不同的东西，不算重复。
- **靠"碰巧"成立的地方**：我只找到一处值得写进注释。`Peer.owner` 取 `self.requests` 里**第一个**条目当占用者（`transport.py:141-144`）。这依赖两件事同时成立：字典保持插入顺序，以及 `asyncio.Lock` 按先来先得唤醒等待者（CPython 的实现如此，文档也写明是公平的）。现在是对的；如果以后有人把锁换成别的原语，或者在等待前后重新插入条目，`busy_message` 报的占用者就会错。这处只影响报错文字，不影响正确性，放丙类。
- `daemon status` 的 `active = len(tasks) - 1`（`coordinator.py:770`）依赖"状态请求自己也在 `tasks` 里"，有注释，可以接受。
- 版本不一致时，新版命令行连旧版守护进程会被拒绝（`local_call.py:144-155`，服务端 `local_server.py:64`），连 `daemon stop` 也不行，只能等 5 分钟或用旧版命令行去停。对唯一的维护者来说，这在开发中每次改版本号都会碰到一次。这是可见行为，放丙类。

## 8. 死代码、冗余和兼容代码

**确认的死代码**（全部经过 `grep` 确认，源码和测试里都只有定义处）：

- `pointer_plan.py:8` `COMMANDS = {"tap", "swipe", "timeline", "drag", "pinch"}`：没有任何引用。甲，删 1 行。

`dead.py` 列出的其他候选都是 Typer 用装饰器注册的命令函数，或者框架回调（`AcceptedServer.is_serving`），不是死代码。`protocol.REPLY_JSON_BYTES` 只被契约测试读，它是两端共享的常量，应该保留。

**自制覆盖结果**（24 个 UI 测试文件）：`ui_client.py` 901 行可执行代码没走到 30 行，`ui_output.py` 536/28，`ui_view.py` 749/11，`ui_commands.py` 1,222/16，`node_facts.py`、`output.py` 全部走到。没走到的行我抽查了 `prepare_ui` 的 5 段，全部能从命令行触发（第 2 节），只是没有测试，所以**没有可删的死分支**。

**只被测试调用的生产代码**：没有找到。测试直接调用 `prepare_ui`、`is_target` 这类函数，但生产路径也在用。

**兼容旧版本的代码**：搜了 legacy、compat、old、previous、migrate、version 等词，全部看过，**没有兼容旧协议、旧字段或旧 APK 的分支**。版本检查都是"必须完全相同"（`local_server.py:64`、`local_call.py:144`）。唯一的痕迹是 `history.py:34-37` 清理历史时仍然把基线版本写的 `.xml`、`.source` 文件算进配额，好让旧工作区的文件也能被回收。现在只写 `.txt`/`.json`（`ui_client.py:769`）。这两个后缀删不删都行，收益可以忽略，不单列。

**冗余（甲）**：

- **甲-4：把"回复丢了就报 UNKNOWN，其他错误报 not sent"收成一个函数。**
  - 位置：`app.py:437-442`、`ui_client.py:175-180`、`job_commands.py:378-383`、`:441-446` 四处写法相同；`coordinator.py:196-206` 手写了一个和 `rejected()` 等价的 `Result`，只多带了耗时字段。
  - 现状：这是整个工具最要紧的一条规则（回复丢了不能断定没发出，所以不能当 not sent，否则调用方会重发）。它现在有 5 份。
  - 建议：在 `protocol.py` 加 `def outcome_of(command, error: Fault) -> Result`（TransportFailure→`uncertain`，否则→`rejected`），5 处都改成调用它；`coordinator.py` 那处用 `rejected(...)` 加上 `data=timings`。
  - 收益：约 −15 行；以后改这条规则只改一处，不会出现"四处改了三处"。
  - 风险：低。要确认 `coordinator.py` 那处的 `data` 仍然带 `deviceConnectMs`。保护它的测试有 `test_request_budgets.py`、`test_connection_lifecycle.py`、`test_jobs.py`。
  - 工作量：小。验证：跑上述测试。
- **甲-5："节点类等待成功"在 `ui_client.py` 里判断了三次。**
  - 位置：`observation_body_needed:693-696`、`deliver:719-721`（`node_wait`）、`finish_delivery_result:1089-1093`（又一次 `node_wait`）。三处都是"`wait`、done、条件是 selector 或 text"。
  - 建议：在 `deliver` 里算一次，作为参数传给 `finish_delivery_result`，并让 `observation_body_needed` 用同一个辅助函数。
  - 收益：交付规则里一个概念只定义一次。以后给 `wait` 加新条件时，不会改了一处漏掉另外两处（漏掉的话，正文会交付了却按"没要求"处理，退出码就会错）。约 −6 行。
  - 风险：低。保护它的是 `test_ui_delivery.py`、`test_ui_reading_delivery.py` 里的 wait 用例。工作量：小。验证：现有测试。

## 9. 类型和静态检查

- 配置（`pyproject.toml`）：ruff 规则 `E F I B SIM C4 UP PT` 加几条 RUF 和 `ARG001`、`S101`，行宽 88；mypy 开了 `disallow_untyped_defs`、`disallow_any_generics`、`warn_unreachable`、`warn_unused_ignores` 等严格项。`ruff check androidctl/src` 无告警。
- `# noqa` 2 处，都在 `file_jobs.py:262,354`，用来压 `assert`（`S101`），都是内部不变量检查，合理。`# type: ignore` 0 处。`cast(` 20 处。
- `Any` 出现 237 次，其中 174 次是 `dict[str, Any]`，也就是 JSON 线上数据。主机端的线上模型只把外壳做成了 pydantic（`Result`、`Problem`），`data` 是自由字典。这是有意的：结果字段由设备端定义，用共享契约样本对拍（`contract/wire-contract.json`、`test_wire_contract.py`），在主机端再写一遍类型等于第三份定义。**不建议**为 `data` 补类型。另外约 20 处 `ctx: Any`，是因为 Typer 0.27 的 `Context` 类型来自它内嵌的 click，写成具体类型收益很小。
- **私有接口**：`typer._click.*`（`app.py:19,55`、`cli_options.py:10`）和 `ctx._protected_args`（`app.py:1059`、`ui_commands.py:92`）。依赖里 `typer==0.27.2` 是精确锁定，所以现在没问题。将来升级 Typer 时这几处会最先坏，值得在升级清单里记一笔（丙）。

## 10. 丙类（合入后再说）

- **丙-1：把逐命令的知识收回到命令自己那里。** `requested_action`（`ui_client.py:50-94`，按命令拼"请求了什么"摘要）和 `prepare_ui` 里逐命令的检查，可以移到 `ui_commands.py` 各命令的闭包里，由 `UiInvocation` 带出去。收益：加一个命令少碰一个文件。之所以放以后：多个参数同时出错时先报哪条可能会变（看得见），`requested` 会进 `--json`，需要对照导出；而且现在是对的。
- **丙-2：`reading_view` 拆成三个函数**（选节点、带省略的投影、按字符截断），只是移动代码。
- **丙-3：在 `Peer.owner` 写明它依赖"插入顺序 + 公平锁"**（第 7 节）。
- **丙-4：版本不一致时允许 `daemon stop`**（只放行这一个方法）。这对开发循环有用，但它是可见行为，而且要想清楚旧守护进程的停止协议是否兼容。
- **丙-5：三套首行渲染**（`Output.heading`、`app.render_summary`、`ui_output.result_line`）对 `reason` 的转义不一致：`heading` 不做 `display_name`，另外两处做。统一会改变非 UI 命令首行的转义，看得见，等有需要时再说。
- **丙-6：升级 Typer 前检查 `typer._click` 和 `_protected_args` 的用法。**

## 11. 核对过、写得好、不要动的部分

- `protocol.py`：`Result`、`Fault`、`TransportFailure` 的区分简单明确；`completed`、`rejected`、`uncertain` 三个构造函数。
- `transport.Peer`：本地和设备两种对端共用一套请求、占用和关闭规则，`TransportFailure` 只在"可能已送达"时抛出。
- `daemon.py`、`local_call.py`、`local_server.py`：生命周期和收尾顺序清楚，失败会写进状态文件，命令行能读到。
- `state.py`、`identity.py`、`private_files.py`、`user_files.py`、`file_jobs.py`：基线代码，三轮几乎零改动。
- `output.Output`：标准输出或错误输出写失败时，把错误并入结果而不是丢掉，并且防止退出时管道错误改掉退出码（`output.py:109-117`）。这是少见的细致，保留。
- `ui_view.py` 的投影和打印：一条直线，覆盖几乎满，`is_target` 有跨语言样本对拍。
- 原因码登记测试（`test_reason_codes.py`）：用 AST 抓出两端所有字面量原因码，逼着新码进码表。机制本身好，码表内容另有人查。
- `ui_commands.py` 已经做过的样板收敛（`Annotated` 别名、`add_action`、`add_global`），不需要再加一层装饰器。

## 12. 总体评价：新维护者要做两件常见的事

**加一个新的 UI 命令**，主机端要碰 4 到 6 个文件：`ui_commands.py`（注册和选项），`ui_client.py`（`requested_action` 加摘要；需要时在 `prepare_ui` 加检查），`ui_output.py`（有特殊首行字段时），`protocol.READ_ONLY_COMMANDS`（只读命令），`app.main`（想给 Typer 用法错误补示例时），加上测试。设备端还有命令分派、契约样本和指引。**最容易踩的坑是 `READ_ONLY_COMMANDS`**：这一个集合同时决定 6 件事，包括要不要附 `requested`（`ui_client.py:169`）、要不要交付正文（`:698`）、done 首行是否精简（`ui_output.py:113`）、是否显示 `dispatchStarted`（`:249`）、是否加"观察不可用"（`:189`）、UNKNOWN 时说哪句话（`:444`）。漏加或错加不会报错，只会让首行和交付悄悄变样。建议在这个集合旁边写一行注释，列出这几处影响（几分钟的事，可以随甲类一起做）。

**给某个命令的首行加一个字段**：如果这个命令在 `COMMAND_FIELDS` 里（剪贴板、通知读取、`select`、`open`、`scroll-until`、`wait`），做完甲-1 之后改一行表项加测试即可；否则要在 `result_line` 的合适位置加一个事实函数或条件。坑有两个：一是字段位置由调用点决定，不由表决定；二是 done 时的精简规则分散在 `concise_success`、`SUCCESS_FIELDS` 和各事实函数自己的 `result.result == "done"` 判断里，甲-1 能消掉其中一处。设备端要先产出这个字段，并更新契约样本。
