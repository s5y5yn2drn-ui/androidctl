# 子评审 154：跨端——契约、原因码、命令面、两端重复（候选 `89c9675`）

## 结论（先读这里）

总体：跨端这一层**比两端内部干净**。没有为旧 APK、旧协议留的兼容代码（版本严格相等），节点默认值、动作名、文字折叠和各种上限都有共享样本守着，指引首页和专题已经改成"链接不重抄"。问题集中在四处：几张两端手抄、没有任何东西核对的表；一个只在首行出现、`--json` 里找不到的合成词 `change=`；一张没有运行时读者的 150 行"下一步"文字表；和一族几乎没人用、却两端各校验一遍的 `open` 启动参数。

最值得做的五件事：
1. **甲**：主机端 `is_target` 比设备端 `publicTarget` 多一条"屏外且只广告 SHOW_ON_SCREEN 也算目标"，共享样本没有覆盖这种节点。补一个样本，钉住这条差异或者两端统一（§4.1）。
2. **甲**：两端手抄的按键表、两张动作 ID 表、手势上限放进契约文件的 `vocabulary`/`limits` 一起核对。约 30 行测试改动，以后不会悄悄走样（§4.2）。
3. **乙**：原因码表的 `actions` 列（24 KB、150 句）没有运行时读者，建议只留 `code` 和 `category`，或者整张表降为文字说明。另一个选项是把 150 个码按"调用者下一步"并成约 40 个（§2）。
4. **乙**：`change=` 是主机用约 70 行优先级规则从 6 个字段合成的词，`--json` 里没有同名字段。建议在 `data` 里加上同一个词（§5）。
5. **乙**：`open` 的意图参数族（`--data/--mime-type/--category/--component/--extra/--grant-read-uri-permission/--package`）68 次运行一次没用过，两端各约 210 行校验，契约样本里有 16 份 `open` 回执。建议只留 `--url`、`--action`、`--move-existing`（§1.3 Q1）。

---

## 0. 口径与依据

- 命令面：用 `S/r9/venv9` 的 Typer 应用逐个枚举叶命令和参数（脚本 `S/agents18/154/surface.py`），得到 61 个叶命令、355 个"命令—参数"对（不含 `--device/-s/--workspace-root/--json` 这四个每条命令都接受的全局参数）。另外导出基线 `7d5be70` 的命令面作对照（`surface_base.py`）。
- 使用：`usage.py` 解析两轮 `cli-index.json` 的 argv。本轮 22 次运行共 707 条命令；上一轮 48 次运行共 1,095 条命令，**其中 10 次是基线代码**（`r7-*-baseline-*`），它们的 `--print` 之类参数已不存在，所以表里上一轮列有少量旧参数的计数。
- 原因码：`codes.py` 在两轮全部 stdout/stderr 中搜 `code=X` 和 `"code": "X"`；`codesites.py` 统计各码字面量在两端源码、测试、契约、指引中出现的次数。`range`、`size`、`offset`、`output` 这些码名同时是普通单词，计数偏高，只看量级。
- 行数估法：按能力把专属文件的 `wc -l` 加起来（两端主代码＋专属测试），共享文件不计。所以是下限，误差约 ±30%。
- 所有脚本和中间 JSON 在 `S/agents18/154/`。

---

## 1. 命令面使用台账

### 1.1 全表（本轮 22 次 / 上一轮 48 次；参数后的数字是"本轮/上一轮"用过的命令条数）

| 命令 | 本轮 | 上一轮 | 用过的参数 | 两轮都没用过的参数 |
| --- | ---: | ---: | --- | --- |
| `snapshot` | 158 | 235 | `--all` 6/0；`--raw` 5/1；`--cached` 5/0；`--screenshot` 41/72；`--marks` 1/0 | --in --window --windows --all-windows --boxes --depth --interactive --max-chars --timeout --image-format --image-out --out |
| `wait` | 3 | 2 | `--contains` 3/2；`--timeout` 0/2 | --app --gone --idle --screen-change --any-of --role --name --text --id --in --window --windows --all-windows --no-print |
| `find` | 5 | 2 | `--all` 2/1 | --context --boxes --depth --interactive --max-chars --raw --timeout --out --print |
| `locate` | 0 | 0 | — | 全部 16 个 |
| `action` | 0 | 0 | — | --action-id --action-name --action-label 及通用 8 个 |
| `range` / `select` | 0 | 0 | — | 通用 8 个 |
| `reveal` | 5 | 0 | — | 通用 8 个 |
| `click` | 261 | 386 | `--role` 0/14；`--name` 0/40；`--touch` 0/2；`--screenshot` 9/20；`--no-print` 0/11 | --text --id --in --window --windows --all-windows --timeout --settle |
| `check` / `uncheck` | 10 / 6 | 2 / 1 | `--screenshot` 1/1；`--settle` 0/1 | 选择器、范围参数 |
| `focus` / `expand` / `dismiss` | 0 | 0 | — | 全部 |
| `long-click` / `collapse` | 4 / 0 | 2 / 2 | `--role`、`--name` 少量 | 其余 |
| `ime` | 8 | 7 | — | 全部 12 个 |
| `key` / `type` | 6 / 4 | 4 / 2 | `type --via` 4/2 | 范围、时限参数 |
| `back` / `home` / `recents` | 41 / 6 / 10 | 63 / 8 / 15 | `--screenshot` 少量 | --timeout --settle |
| `wake` | 0 | 0 | — | --timeout |
| `open` | 22 | 17 | `--url` 1/0；`--action` 2/4；`--move-existing` 1/0；`--screenshot` 6/3 | **--data --mime-type --category --component --package --extra --grant-read-uri-permission** --timeout --settle --no-print |
| `fill` | 42 | 121 | `--submit` 18/73；`--role` 0/7；`--name` 0/2 | --text --id --in --window --windows --all-windows --timeout --settle |
| `scroll` | 46 | 96 | — | 全部 12 个 |
| `scroll-until` | 25 | 22 | `--max-steps`、`--contains` 25/22；`--timeout` 15/20 | 选择器、范围、--settle |
| `screenshot` | 11 | 30 | — | --region --image --timeout --image-format --marks --image-out --print |
| `tap` / `swipe` / `pinch` | 1 / 0 / 0 | 20 / 20 / 2 | `--image`、`--duration`（几乎都在基线运行里） | --timeout --settle |
| `timeline` / `drag` | 0 | 0 | — | 全部 |
| `shell` / `push` / `pull` / `job *` | 0 | 0 | — | 全部 |
| `pair` / `devices` / `use` / `apk` / `skill` | 0 | 0 | — | 全部 |
| `status` / `apps` / `help` | 4 / 5 / 1 | 9 / 8 / 3 | — | — |
| `session open` / `close` | 13 / 4 | 5 / 5 | `--display` 13/5；`--replace` 1/0；`--return-tasks` 1/0 | --idle --discard-tasks |
| `session takeover`、`device *`、`daemon *` | 0 | 0 | — | 全部 |
| `clipboard get/set/clear` | 0 | 0 | — | --timeout |
| `notifications`（不带子命令）/ `list` / `get` | 6 / 0 / 0 | 5 / 1 / 0 | `--screenshot` 6/4 | --timeout --settle |
| 根命令 | — | — | — | `--version --install-completion --show-completion` |

汇总：61 个叶命令中有 **32 个两轮一次都没用过**；355 个"命令—参数"对中有 311 个没用过；62 个不同的参数名中有 38 个从没出现过（包括选择器 `--text`、`--id` 和全部四个范围参数 `--in/--window/--windows/--all-windows`）。和第八轮相比，本轮指引改了以后，`snapshot --cached/--raw/--all`、`reveal`、`open --url/--move-existing` 都开始有人用。这说明"没用过"有很大一部分是指引没教，不是能力没价值。

相对基线，候选新增的命令有 `action range reveal select scroll-until timeline drag pinch type help clipboard* notifications get/list job session* device* daemon*`（其中 `session`/`device`/`daemon`/`job` 是把旧命令收进了分组）。另外，候选给所有动作命令加了 `--windows/--all-windows`，给 `open` 加了整族意图参数。

### 1.2 实现规模（估算，主代码＋专属测试）

| 能力 | 两端主代码 | 专属测试 | 两轮使用 |
| --- | ---: | ---: | --- |
| shell 和作业（`ShellJob*`、`ShellProtocol`、`OutputStore`、`JobTable`、`job_commands.py`） | ~1,370 | ~1,510 | 0 |
| 文件传输（`FileJob*`、`TransferHandle`、`NativeFiles`、`file_jobs.py`、`user_files.py`，另有 C 约 1,000 行） | ~1,780 | ~2,940 | 0 |
| 剪贴板（`Clipboard*`） | ~550 | ~290 | 0 |
| 借用粘贴（`BorrowedPaste.kt`，冻结块） | ~410 | ~550 | `type --via paste` 少量 |
| 手势（`PointerPlan`、`PointerGesture`、`pointer_plan.py`） | ~590 | ~370 | 基线 40 次，候选 3 次 |
| `open` 意图参数族（`ActivityIntent.kt`、`activity_intents.py`，不含 `ActivityLaunch` 的启动/落地部分） | ~430 | ~430，另加契约 16 份样本 | `--action` 6 次 |
| 按键（`KeyPlan`、`KeySequence`、`input_keys.py`） | ~430 | ~650 | 10 |
| range/select/action（`NodeRange`、`NodeSelection`、`NodeActions`） | ~270 | ~？（分散在 `UiActionsTest` 等） | 0 |
| 通知读取（`Notification*`） | ~530 | ~420 | 12 |
| 唤醒（`DeviceWake`） | ~80 | ~280 | 0 |

### 1.3 两轮都没用过的，逐个归类

- **(a) 任务没覆盖到，但显然有用**：`shell`、`push`、`pull`、`job *`（这批任务都只在界面上操作）；`clipboard *`、`notifications get`；`timeline`、`drag`、`pinch`（题目把手势题筛掉了，第八轮评审已经指出）；`focus`、`expand`、`dismiss`、`range`、`select`、`action`（无障碍通用动作，各自都很薄，共用 `UiActions` 的执行骨架）；`wake`；`pair`、`devices`、`use`、`apk`、`skill`、`device *`、`session takeover`（这批运行的设备都是预先配好的，接入和管理类命令自然不出现）；`wait --gone/--idle/--app/--screen-change/--any-of`。
- **(b) 主要给人调试或做特殊读取**：`daemon status/stop`；`snapshot/find/locate` 的 `--boxes --depth --interactive --max-chars`；`--image-out`、`--out`；各动作命令的 `--timeout`、`--settle`。这些参数实现都不重（主要在 `ui_view.reading_view` 约 165 行和 `cli_options.py`），保留的代价小。
- **(c) 为某次评审加的、看不出真实需求的**：
  - `open` 的意图参数族，除 `--url`、`--action`、`--move-existing` 以外的那些（见下面的 Q1）；
  - 动作命令上的四个范围参数并存（`--in`、`--window`、`--windows`、`--all-windows`），在 17 个命令上 0 次使用，其中 `--window N` 和 `--windows N` 的区别要读 `observations.md:95-101` 才知道（Q2）；
  - Typer 自带的 `--install-completion/--show-completion`。调用方是模型，用不上补全，留着只会让 `--help` 多两行（Q3，很小）。

**Q1（乙）`open` 意图参数族怎么处理？** 背景：第八轮（取-17）裁决"冻结，下次改到时再考虑"。现状是 `activity_intents.py:29-191`（主机端完整校验，包括 Float 溢出中点 `FLOAT_OVERFLOW_MIDPOINT` 这种精确到二进制位的判断）和 `ActivityIntent.kt:56-198` 两端各写一遍；契约文件 `actionResults` 的 66 份样本里有 16 份是 `open`（全文件最大的一类）；`ActivityLaunchTest.kt` 有 1,320 行。使用证据：两轮 1,802 条命令里，`--data/--mime-type/--category/--component/--extra/--grant-read-uri-permission/--package` 都是 0 次，`--action` 6 次，`--url` 1 次，`--move-existing` 1 次。
- A 不动。
- B 只留 `<package>`、`--url`、`--action`、`--move-existing`，其余删掉；特殊 Intent 走 `shell am start`。好处：两端约 300 行主代码和约 300 行测试可以删，契约少 8 到 10 份样本，原因码 `appNotLaunchable` 里"provide a supported explicit intent"那半句也可以去掉。代价：要构造带 extra 的 Intent 时，调用者得自己写 `am start`，而且拿不到 `open` 的落地观察。
- C 参数保留，但从指引里删掉（指引现在每个参数只提到 1 次），并删掉主机端那份重复校验，只留设备端（见 §4.2）。好处：主机端少约 150 行，能力不丢。代价：参数出错时报错文字会变短。
- 推荐 B；如果不想丢能力就选 C。

**Q2（乙）四个范围参数要不要并成三个？** `--window N`（"Task window ID"）和 `--windows N`（窗口集合，可以重复）在单个窗口时语义几乎相同，两端为此各维护一个分支（`ui_commands.py:285-312`、`UiScope.kt:8-45`）。A 不动；B 把 `--window` 并进 `--windows`。B 的好处是少一个互斥分支和一种报错，代价是改命令参数、改指引的一段。使用证据：0 次。推荐 A。这件事收益小，放在发版前做不值得，可以记成丙。

**Q3（乙，很小）** 用 `typer.Typer(add_completion=False)`（`app.py:75`）去掉两个补全参数。收益：根 `--help` 少两行，调用者少两个无关的选项；风险：无。推荐做。

---

## 2. 原因码码表（冻结块之一）

### 2.1 现状

- 150 个码，按"下一步类别"分：report 26、user 25、prepare 19、alternative 17、internal 17、adjust 16、retry 14、observe 12、verify 3、done 1。
- 按产生方（字面量粗计）：只有设备端产生的约 80 个，只有主机端产生的约 36 个，两端都产生的约 34 个（其中有些是普通单词撞名，例如 `range`、`size`）。internal 类的 17 个里，`gatewayNotReady`、`pairingOnly`、`pairingStore`、`revokeUnconfirmed`、`staleWorker`、`workerBusy`、`workerDirectory`、`workerExitUnconfirmed` 这 8 个只在手机上的管理界面出现，不会到达 CLI。
- **消费者**：主机端真正按码分支的只有 7 处：`unexpectedTaskMove`（`ui_output.py:439`）、`daemonStopped`（`app.py:996,1017`）、`privatePermissions`（`private_files.py:227`）、`deviceNotFound`（`coordinator.py:298`）、`publishUnsupported`（`file_jobs.py:417`）、`temporaryCleanup`（`file_jobs.py:542`）、`protocolMismatch`（`transport.py:293`）。设备端内部把码当控制流用的约有 15 处（`collectionLimit`、`scopeUnknown`、`rootUnavailable`、`routeUnavailable`、`sessionRequired`、`collectionProtocol` 等）。指引点名的码只有 7 个：`busy`、`connectionBusy`、`covered`、`unexpectedTaskMove`、`stale`、`arguments`、`changed`。
- **出现情况**：68 次运行的全部输出里只出现过 9 个码：`stale` 10 次、`scopeUnknown` 7 次、`notReady` 6 次、`rootUnavailable` 4 次、`workspace` 2 次，`actionUnavailable`、`sessionRequired`、`arguments`、`routeUnavailable` 各 1 次（另有旧码 `staleRef` 2 次，出自基线运行）。**141 个码从没出现过。**有 34 个码在两端测试里都没有被断言过（`magnificationActive`、`queueFull`、`windowsUnavailable`、`clipboardUnconfirmed` 等）。
- **码表 `contract/reason-codes.json`**（24.6 KB）有 `code`、`category`、`actions` 三列。CLI 不读它，也不打包，指引不引用它；唯一的读者是 `androidctl/tests/test_reason_codes.py`（191 行）。这个测试用 AST（Python）和正则（Kotlin）扫源码，把扫到的码和表做双向比对。Kotlin 那半边靠 `KOTLIN_FORWARDED` 白名单（8 个文件）和 4 条"有限表达式"正则来识别动态构造的码。
- **加一个码要动几处**：①产生方源码；②码表加一行（写类别和一句下一步）；③如果码是动态构造的，还要改测试的白名单或正则；④断言这个码的测试；⑤如果它出现在已采样的回执里，要重导契约文件；⑥要调用者分支的话，改指引。真正有保护作用的是①和②的双向比对，它能防止"拼错码"和"码没登记"。③是这套正则扫描自己带来的成本，跟码本身无关。

### 2.2 能不能合并（调用者的下一步相同）

从 `actions` 文字看，下面几组的"下一步"实质相同，只是对象不同：
- 传输完整性：`chunk`、`hash`、`offset`、`size`（"report，或在原任务结束后重传"）；
- 树超限：`nodeLimit`、`treeByteLimit`（两句文字几乎一样）；
- 主机证书：`certificate`、`certificateExpired`、`certificateClock`、`tlsIdentity`（都是"找用户处理证书/时钟"）；
- 私有目录：`privatePermissions`、`privatePermissionsRepair`；
- 放大：`magnificationActive`、`magnificationOverlay`；
- Shizuku：`shizukuMode`、`shizukuPermission`、`shizukuUnavailable`；
- 剪贴板换路：`clipboardTransfer`、`clipboardUnavailable`、`clipboardUnconfirmed`（都是"换一种输入方式"）；
- 管理界面专用的 8 个 internal 码。
这些组加起来约 30 个码可以并成约 9 个。如果再按类别粗并（例如所有 report 并成 `internal`，所有 user 并成几类），150 个可以到 40 个左右。

### 2.3 问题（乙）

**Q4 原因码码表怎么处理？**
- A 不动。维护者每加一个码，仍要写一句不会有人读的"下一步"。
- B 按"调用者下一步"合并，从 150 个并到约 40 个：保留指引点名的 7 个、主机按码分支的 7 个、设备内部当控制流用的约 15 个，其余按类别并（例如 transfer 一类、certificate 一类、userAction 一类、report 一类），用 `subject`/`argument` 区分对象。好处：码表、测试、指引都变小，调用者要认的码更少。代价：`code=` 的取值是可见行为，要改约 80 处产生方和约 100 处测试断言，契约样本也要重导；而且 141 个没出现过的码本来就没有调用者在依赖，所以合并的实际收益主要在维护者这边。工作量：大。
- C 码保持原样，把码表降为普通说明：删掉 `actions` 列（或整张表），双向登记测试只保留"源码里扫到的码都在一个列表里"，或者干脆删掉。好处：删 24 KB 文字，加码时少写一处，以后也不会出现"文字和实际下一步走样"；对调用者完全不可见（表不进 CLI 输出，也不打包）。代价：新码重复已有含义的情况只能靠评审发现。工作量：小。
- 推荐 **C 的一半**：保留 `code` 和 `category` 两列，以及双向比对测试，删掉 `actions` 列。同时把 `AGENTS.md:49` 改成"新码先找同类别里能复用的码"。B 的风险和工作量都大于收益，放丙。

---

## 3. 契约样本文件 `wire-contract.json`

### 3.1 怎么生成、怎么校验

- Kotlin 测试 `WireContractTest.deviceProjectionAndTransferMatchTheSharedContract`（`WireContractTest.kt:23-27`）调用真实的投影和回执构造代码生成一份完整契约。设置了 `ANDROIDCTL_CONTRACT_OUTPUT` 时，它把结果写出去，然后**故意失败**（`:138-147`）；没设置时，就和仓库里的文件逐段比对：类型、数值、数组顺序都必须一致，只有对象键序和带名字样本的外层顺序可以不同。资源目录直接指向 `../contract`（`android/app/build.gradle.kts:183`）。
- Python `test_wire_contract.py`（1,598 行，201 项，0.4 秒）读同一个文件，把每份样本送进 `Result`、`UiClient`、`ui_output.result_line`，再和手写的**预期首行和后续行**比对（`ACTION_EXPECTED`、`COMPOUND_EXPECTED`、`WAIT_EXPECTED` 等，`test_wire_contract.py:148-452`）。`test_named_sample_coverage_is_exact` 要求每份样本都有 Python 侧的预期。
- 体量：24 段。`actionResults` 有 66 份样本、4,731 行，按命令分是 open 16、scroll-until 10、click 7、session.close 5 等；`pasteResults` 有 9 份（738 行）。自基线以来，15 个提交改过这个文件。
- **"只能在 Windows 上导出"这个说法在候选里已经不成立**：候选的 `AGENTS.md:57-89` 同时给了 PowerShell 和 POSIX 两套命令，机制本身也没有 Windows 专属的东西。真正的门槛是：导出要跑 Gradle JVM 单测，所以要 JDK 加 Android SDK（不需要 NDK）。
- 改一个字段要走几步：①改设备端产生方；②带环境变量导出（导出后测试故意失败）；③对比候选文件和现有文件，人工审核后替换；④不带环境变量重跑 Kotlin 测试；⑤改 Python 侧的预期行（如果首行受影响）；⑥跑 Python 契约测试。一共六步，其中②到④是机械操作。

### 3.2 它防住了什么，代价是什么

防住的：两端字段名、类型、状态词走样；主机渲染器遇到真实设备回执时丢字段或崩溃。这类问题过去确实出现过（第八轮的 `textFolding`、`nodeEncoding` 都是因为这个才加的）。代价：回执里任何一个字段的增删（哪怕主机根本不读它）都要重导、审 diff；Python 预期写的是整行文字，首行一改，几十份样本的预期都要跟着改（这一批的第 5 项"首行再清一次"就会碰到）。

### 3.3 有没有更轻的做法

只核字段名和类型的模式校验，会丢掉最有价值的那部分：同一份真实回执经过主机渲染后得到什么首行、什么退出码。所以不建议换机制。建议：
- **甲（小）**：在 `Taskfile.yml` 加一个 `contract:export` 任务，把②到④合成一条命令（导出、复制、重跑校验）。好处：维护者不用再手动设、清环境变量，也不会忘了替换。风险：无，只是开发工具。验证：在有 SDK 的机器上跑一次。
- **丙**：给 `open` 的 16 份样本和 `scroll-until` 的 10 份样本去重，只留走不同主机渲染分支的那些（估计能删 8 到 12 份，约 1,000 行）。等 Q1 定了再做；需要逐份确认它对应的主机分支。
- **丙**：Python 预期改成只比对首行里的关键字段（`parse_result_line` 已经能解析成字典），不再逐字比较后续行。好处是首行文字一改，不用跟着改几十份样本的预期；需要逐个确认哪些断言在保护可见文字。

---

## 4. 两端各写一份的逻辑

| 对 | 为什么两端都有 | 现在靠什么保证一致 | 判断 |
| --- | --- | --- | --- |
| `node_facts.py` ↔ `NodeFacts.kt`/`NodeEncoding` | 设备端省略默认值，主机端要补回来 | 契约 `nodeEncoding`（默认值和完整动作名表）双向比对 | **核过，写得好，不要动。** |
| `ui_view.is_target`（`ui_view.py:162-178`）↔ `UiSemantics.publicTarget`（`UiSemantics.kt:59-60`）＋`NodeActions.independent`（`NodeActions.kt:11-45`） | 主机打印时要判断哪些行带 ref，设备端在选择、标注里也要判断 | 契约 `nodeTargets` 6 份样本；**两张动作 ID 表是手抄的**（主机 `PARAMETERIZED_ACTIONS` 12 个、`ORDINARY_VIEW_ACTIONS` 8 个整数字面量） | **有一处不一致**，见 4.1 |
| 文字折叠 `ui_view.folded` ↔ `UiCondition.folded` | find 在主机端执行，wait 在设备端执行 | 契约 `textFolding` 和 `entityForms` | 核过 |
| 角色、可要求的动作词表 | 主机端离线校验 `--role/--action` | 契约 `vocabulary` | 核过 |
| `input_keys.py:7-25,28-80` ↔ `KeyPlan.kt:19-80` | 主机在发出前拒绝错键并给出示例 | **没有任何核对**：17 个键名、3 个修饰键、三段报错文字两边各抄一份 | 4.2 |
| `pointer_plan.py:11-52` ↔ `PointerPlan.kt:121-185` | 同上，主机还要检查总时长不超过时限 | 没有核对：上限 60000 ms、1 到 2 根指针、最少两个关键帧，两边各写一份，报错文字不同 | 4.2 |
| `activity_intents.py` ↔ `ActivityIntent.kt` | 同上 | 没有核对：7 种 extra 类型、包名正则、Float 溢出判断各一份 | Q1 |
| 范围互斥 `ui_commands.scope` ↔ `UiScope.normalize` | 同上 | 没有核对，但规则只有"四选一" | 不动 |
| `change_summary`（`ui_output.py:463-533`）↔ `ObservedChange.kt` | **不是重复**：设备端只做比较，产出 `observedChange`、`effect`、`settle`、`verification`，主机端按优先级合成一个词 | — | 见 §5 |
| 首行问题字段 `ui_output.reason_facts`（`:226-241`）↔ `Output.error_fields`（`output.py:71-79`） | 同一端里抄了一份 | 无 | 第八轮 130 号报告已经指出，现在仍然没改。甲，小：`reason_facts` 改成调用 `output.error_fields`，少 6 行。由现有的 `test_result_output.py` 和契约首行测试保护 |

### 4.1 甲：`is_target` 两端不一致（屏外加 SHOW_ON_SCREEN）

- 现状：`fb35dbf` 只在主机端加了 `fact(node,"visible") is False and 16908342 in action_ids(node)`（`ui_view.py:175-176`）。设备端的 `publicTarget` 没有这一条：`SHOW_ON_SCREEN` 在 `NodeActions.ordinaryViewActions` 里，所以不算独立动作。结果是，一个屏外、只广告 show-on-screen 的节点，主机打印时当作目标给出 ref，设备端在行标签、选择上下文（`UiSemantics.kt:167,373`）里不把它当目标。`nodeTargets` 的 6 份样本里没有这种节点，测试发现不了。
- 建议：先确认这是有意的（主机是为了让 `reveal` 有 ref 可用）。如果是有意的，就在 `WireContractTest.nodeTargets()` 加一份 `offscreen-show-on-screen` 样本，在样本里单独记下主机端的预期，并在注释里写明两端为什么不同。如果不是有意的，就把这条加到设备端的 `publicTarget`。
- 收益：消掉一处没人看守的两端分歧。将来改目标判定的人能从样本里看到这条例外。
- 风险：只补样本时没有行为变化；如果改设备端，标注（marks）和行标签可能多出目标，需要设备验证。
- 工作量：小。验证：补样本只需要跑两端契约测试；改设备端需设备。

### 4.2 甲：把手抄的表放进契约一起核对

- 现状：按键名和修饰键、两张动作 ID 表、手势上限（60000 ms、最多 2 根指针）在两端各是一份字面量，没有测试比对。要是只在一端加了一个键（例如 `page-up`），主机端会先拒绝，设备端支持也用不上，而且不会有测试失败。
- 建议：`WireContractTest.selectorVocabulary()` 再导出 `keys`、`modifiers`，`nodeEncoding()` 再导出 `parameterizedActions`、`ordinaryViewActions`，`limits` 加上 `MAX_POINTERS`、`MAX_GESTURE_MS`；Python 契约测试拿这些和 `input_keys.KEYS`、`ui_view.PARAMETERIZED_ACTIONS` 等比对。
- 收益：以后改其中任何一端，测试就会失败；约 30 行测试代码，产品代码不动。
- 风险：无可见变化。需要重导一次契约文件。
- 工作量：小。验证：两端契约测试。

### 4.3 能不能只留一端

主机端做校验的唯一可见好处是：不用连设备就能拒绝错参数，而且报错带示例（设备端的文字更短，例如 `KeyPlan.kt:57` 的 "Use type [REF] TEXT --via keys|paste; paste requires REF"）。报错文字算可见行为，所以"删掉主机端那份"属于乙。按键和手势两对加起来只有约 130 行，删的收益不大，**建议保留，只做 4.2 的核对**。意图校验那一对（约 150 行主机端代码）跟 Q1 一起决定。

---

## 5. 结果词、退出码、首行和 `--json`

`--json` 打印的是 `Result.wire()`，基本等于设备回执加主机补的字段（`ui_client.py:1161-1167`）。`result` 和退出码在两种格式里一致（退出码由 `protocol.py:69-81` 统一计算）。首行里有一批**只有首行才有**、或者**和 JSON 字段不同名**的事实：

| 首行写法 | JSON 里对应的东西 | 性质 |
| --- | --- | --- |
| `change=changed/unchanged/unknown/unsettled/loading` | 没有同名字段。它由 `observedChange.state`、`effect.state`、`settle`、`verification`（包括 fill 各步骤里的）、`loading`、`noChangeObserved` 按约 70 行优先级规则合成（`ui_output.py:463-533`） | **只有首行有，JSON 调用者要自己重做这套规则** |
| `timing=before-action` / `timing=ref-repair` | `snapshotBeforeAction` / `freshRepair` | 改了名 |
| `channel=touch` | `selected.action == "touch"` | 改了名 |
| `cached` / `fresh` | `snapshotCached` | 改了名 |
| `next=ime e15`、"requested text is in focused e15" | `effect.focusedInput.{ref,action}` | 改了名 |
| `display=5`、`coveredBy=[...]` | `landing.matchingTasks[0].displayId` 和筛选后的活动 | 合成 |
| `observationWarning=partial; unavailable=2; ...` | `snapshotCompleteness.*`（`unavailableNodeCount` 在首行叫 `unavailable`） | 合成加改名 |
| "Observation: unavailable; run snapshot."、"loading detected"、"target still offscreen" | 由字段缺失、`loading` 和 `settle` 的组合、`reveal.visible` 推出来 | 只有首行有的句子 |
| `scroll-until` 找到时写的 `scope="last original container subtree"` | 无 | 只有首行有 |

真实例子：本轮 `r8-targeted-longpage-01` 的 `--json open com.chrome.beta --move-existing` 输出里有 `"settle":"unsettled"` 和 `"observedChange":{"state":"unknown"}`，文字模式的首行会写 `change=unsettled`。`contract/README` 写着"JSON keeps complete available facts"，但合成后的那个词恰好不在 JSON 里。指引 `observations.md:130-151` 也没有说这个词怎么从 JSON 字段得出。使用证据：两轮只有 25 条命令用了 `--json`，大多是 `screenshot`/`snapshot`，所以眼下影响小。但这是"同一个事实在两处写法不同"的源头：将来改 settle 规则（例如这一批的第 3 项），文字和 JSON 的读法会继续分叉。

**Q5（乙）`change` 这个词怎么处理？**
- A 不动。
- B 主机在 `data` 里加一个 `change`（取值和首行相同，附上 notes），首行改为直接读这个字段。好处：JSON 调用者不用再重做规则；以后只有一个地方定义这个词。代价：`--json` 多一个字段（只增不改），契约测试的预期要相应增加。工作量：小（约 15 行）。
- C 把合成规则挪到设备端，让设备直接发 `change`。代价是要重导契约、改两端测试，收益和 B 一样。
- 推荐 B。这一批第 5 项"首行再清一次"会改 `ui_output.py` 的同一段，建议一起做。其余改名项（`timing`、`channel`、`unavailable`）建议不动：首行要短，改名有理由。

---

## 6. 指引和 docs 的结构

### 6.1 指引 11 个文件

- 分工清楚：首页 `SKILL.md` 讲开始、主循环、结果表、UNKNOWN 五步、专题索引；专题各管一块；`reference.md` 管退出码、预算、JSON 字段导读。首页和 `reference.md` 之间已经改成链接（例如 `reference.md:69` "Follow the homepage UNKNOWN rules"）。用 6 个词的 n-gram 找跨文件重复，只命中 10 处，大多是同一条示例命令。**核过，结构好。**
- 写在两处以上的规则（语义重复）：
  1. "已经核对过的粘贴：恢复失败时 done 加退出码 1，恢复未知时退出码 3，不要再粘贴"：`reference.md:61-62` 和 `input.md:61-63`。
  2. "已完成的动作不要为了补交付或清理而重做"：`SKILL.md:114`、`reference.md:64`、`input.md:62-63`、`displays.md:63`，共四处，用词各不相同。
  3. 工作屏的五条规则：`SKILL.md:25-31` 的要点列表和 `displays.md` 正文。首页本来就该有摘要，这条可以接受。
- 甲（只做去重，意思不变）：`reference.md:61-62` 两句换成"借用粘贴的恢复结果见 [input](input.md#borrowed-clipboard-paste)"。意思不变的理由是：`input.md:61-63` 已经完整写了 done、exit 1、exit 3 和"不要再 PASTE"这四点。第 2 条保留首页 `SKILL.md:114` 和 `reference.md:64`，`input.md`、`displays.md` 里的那句是在具体情境里提醒，可以保留。收益很小（每次改规则少同步一处），工作量小。

### 6.2 docs 仓库

- 9 个文件（`README`、`architecture`、`development`、`reference/{README,ui,connection,jobs-files}`、`testing/cases`；首页入口表还指向主仓 `AGENTS.md` 和发布说明）分工在 `docs/README.md` 的表里写得清楚，而且明确说"不维护第二套操作教程"。
- 有三处各写一遍的：`docs/reference/ui.md:95-117`"动作后观察"按条复述了 settle 的分类、`noChangeObserved`、"导航动作窗口/标题未变"等判定规则，写法是决定记录（"原……规则保留""删 Google Maps 专用文字"），和代码（`UiPostAction.kt`）、指引 `observations.md:130-151` 构成三份。这一批的第 3 项（带链接节点降级）正好改这条规则，届时三处都要改。docs 仓库 212 个提交里有 56 个改过 `reference/ui.md`，累计加 739 行、删 540 行，这是同步最频繁的一份。
- `docs/development.md:53-100` 的"接口迁移清单"和"旧原因码到当前原因码"带了二十多个提交号和"R7 新增局部归位"这类过程记录。这和 `docs/README` 自己定的规则（"历史讨论留在提交和任务记录"）矛盾。
- 甲（只动 docs）：
  1. 把 `reference/ui.md:105-117` 的逐条判定规则压成"设计意图加取舍"，具体规则指向 `UiPostAction.kt` 的函数和 `observations.md`。收益：以后改 settle 规则时少同步一处、约 15 行密集文字；风险：无（docs 不打包、不对外）。工作量：小。
  2. 迁移清单只留"破坏性变更表"（发版说明要用），把"旧码到新码"两张表压成一行"旧码列表见提交 642799b"，或者干脆删掉。收益：约 45 行历史文字不用再维护。工作量：小。

---

## 7. 版本和兼容

- 主机、App、worker 三者要求版本**严格相等**：`NetworkGateway.kt:66-71`（`X-AndroidCtl-Version == BuildConfig.VERSION_NAME`，否则返回 `protocolMismatch`）、`WorkerConnection.kt:69`、`local_call.py:144-146`（`daemonVersion`）。没有版本协商，没有旧字段别名，没有弃用命令；`surface.json` 里没有隐藏命令。搜 `legacy|deprecat|compat|alias` 只命中平台 API 的 `@Suppress("DEPRECATION")` 和设备别名（`alias` 是用户给设备起的名字）。**核过，没有可删的兼容代码。**
- 唯一和兼容有关的文字是 §6.2 的 docs 迁移清单。补充一点：仓库里有 `v0.3.0` 标签，基线 `7d5be70` 是"prepare version 0.4.0"。旧码 `staleRef` 等在 `v0.3.0` 里已经存在，所以破坏性变更表对发版说明仍然有用，建议保留这张表，只删过程细节。

---

## 8. 核过、写得好的地方（不要动）

- `node_facts.py` 加契约 `nodeEncoding`：默认值和动作名表由设备端导出，主机端逐项比对，是"两端一份事实"的好例子。
- `textFolding`、`entityForms`、`vocabulary`、`limits`、`queryMethods` 这些小段共享样本：成本低，防的正是最容易走样的东西。
- 契约测试里，Python 用真实设备回执驱动真实渲染器，比对首行和退出码，是全项目最有效的跨端保护（201 项，0.4 秒）。
- 版本严格相等、不留兼容层，对一个人维护最省事。
- 主机端按码分支只有 7 处，而且都在自己负责的领域里。码主要给人和调用者读，没有被当作跨端的控制协议滥用。
- 指引首页和 `reference.md`、各专题之间用链接而不是复述。

---

## 9. 汇总清单

| # | 类 | 位置 | 建议 | 收益 | 风险 | 工作量 | 验证 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 甲 | `ui_view.py:175-176`、`UiSemantics.kt:59`、`WireContractTest.kt:206-221` | 屏外 SHOW_ON_SCREEN 节点补样本，或者两端统一 | 消掉一处没人看守的分歧 | 补样本：无；改设备端：需设备 | 小 | 两端契约测试 |
| 2 | 甲 | `input_keys.py`、`KeyPlan.kt`、`ui_view.py:40-54`、`NodeActions.kt:11-36`、`pointer_plan.py` | 键名、动作 ID 表、手势上限放进契约比对 | 防止手抄表走样 | 无 | 小 | 重导契约并跑两端测试 |
| 3 | 甲 | `ui_output.py:226-241` | 调用 `Output.error_fields` | 少 6 行重复 | 无 | 小 | 现有首行测试 |
| 4 | 甲 | `Taskfile.yml` | 加 `contract:export` 任务 | 重导从三步变一步 | 无 | 小 | 有 SDK 的机器跑一次 |
| 5 | 甲 | `skills/androidctl/reference.md:61-62` | 换成指向 `input.md` 的链接 | 少一处同步 | 无 | 小 | 无 |
| 6 | 甲 | docs `reference/ui.md:105-117`、`development.md:53-100` | 压缩决定记录和迁移细节 | 改 settle 规则时少同步一处；少约 60 行历史 | 无 | 小 | 无 |
| 7 | 乙 | `contract/reason-codes.json`、`test_reason_codes.py`、`AGENTS.md:49` | Q4：推荐删 `actions` 列，保留双向登记 | 删 24 KB 没人读的文字 | 对调用者不可见 | 小 | 跑登记测试 |
| 8 | 乙 | `ui_output.py:463-533` | Q5：`data.change` 和首行同源 | JSON 和首行读法一致 | `--json` 多一个字段 | 小 | 改契约预期 |
| 9 | 乙 | `activity_intents.py`、`ActivityIntent.kt`、契约 open 样本 | Q1：意图参数族只留 `--url/--action/--move-existing` | 删约 600 行代码和测试、8 到 10 份样本 | 删掉能力 | 中 | 两端测试；落地需设备 |
| 10 | 乙 | `app.py:75` | Q3：关掉补全选项 | 根 `--help` 更短 | 无 | 小 | `--help` |
| 11 | 丙 | 原因码 | Q4-B：按下一步合并到约 40 个 | 码更少 | 改约 80 处产生方和约 100 处断言 | 大 | 两端全测 |
| 12 | 丙 | `ui_commands.py:285-312`、`UiScope.kt` | Q2：`--window` 并进 `--windows` | 少一个分支 | 命令参数变化 | 中 | 两端测试 |
| 13 | 丙 | 契约 `actionResults`、`test_wire_contract.py:148-452` | 样本去重；Python 预期只比对首行关键字段 | 首行文字变化时少改几十处预期 | 可能漏掉文字保护 | 中 | 逐份核对 |

和这一批已定改动的关系：第 5 项（首行清理）和本报告第 8 条改的是 `ui_output.py` 的同一段，建议一起做。第 3 项（导航降级）会碰到第 6 条提到的 docs 三处同步。第 4 项（`open --url` 首行写处理者包名）不受 Q1 影响，三个选项都保留 `--url`。

## 一句话总体判断

改一个调用者看得见的行为，平均要同步 5 到 7 处：设备端代码、设备端测试、契约样本（重导）、Python 预期行、指引、docs 设计文档，碰到原因码时再加码表。其中**最不值的是原因码表的"下一步"那一列**（没有任何读者）。其次是 docs `reference/ui.md` 里逐条复述代码判定规则的那几段（已经是第三份，而且改得最频繁）。
