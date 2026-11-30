# 167：这一批之后，整个候选好维护了吗（代码质量复看）

评审对象：产品 `69ce1123`（基线 `89c9675`），docs `fa2f1309`（基线 `df1b149`）。只读。

## 1. 一句话结论

**没有"合入前必须处理"的维护性问题。** 13 条内部整理和 6 条删除在源码里都能找到落点，四个难点里有三个确实变轻了，`settle` 循环按约定没动。最要紧的两点：一是 `FillSequence`（fill 的三步编排，含新加的"自动补发提交"）至今没有任何 JVM 测试真正驱动它，只测了它用到的纯函数和进度记录（167-5）；二是生产代码实际只净减约 800 行，"净减 2,800 行"里大半是契约样本和测试（167-11）。两点都放到合入后处理即可。

## 2. 核了什么、怎么核的

- 设备端：通读 `UiActions.kt`、`FillSequence.kt`、`FocusedInput.kt`、`UiPolling.kt`、`UiBudget.kt`、`UiPostAction.kt`、`DisplayTasks.kt`、`UiEffect.kt`、`HiddenApi.kt` 头注释，并看了 `Sessions.kt`、`ActivityLaunch.kt` 等文件相对基线的差异；按提交统计了产品、测试、契约、指引各自的增减。
- 主机端：读 `ui_output.py`、`protocol.py`，以及 `app.py`/`coordinator.py`/`job_commands.py`/`ui_client.py` 这一批的差异。在 `$S/r10/run` 实跑全部主机测试（`--durations=25`），另跑 ruff、mypy；用 `git archive` 取出基线测试在临时目录只做收集，用来比数量。
- 死代码：自写脚本（`$S/agents20/tmp-167/dead*.py`、`pydead.py`）按函数名统计两端"声明之外的引用次数"；全仓搜 `TODO/FIXME`、注释掉的代码、`@Suppress`。Kotlin 没有编译环境，结论是"按名字搜索"的把握。
- 真实运行：统计十六次正式运行里 25 条 `fill` 的首行（`efficiency/r9-*/evidence/cli/*/child.stdout`）。
- docs：读了 `development.md`、`reference/ui.md` 全文，以及其余文件相对基线的差异；把 docs 里出现的驼峰类名和产品仓逐个比对。

## 3. 发现

### 3.1 确定缺陷

**167-1 docs `reference/jobs-files.md:102` 写了三个产品里不存在的类名（合入后）。** 这句列出 `HostTransfer`、`TransferIo`、`FileTarget` 作为"维护时要分别核的职责"。产品仓 `69ce1123` 和 `89c9675` 都搜不到这三个名字（`git grep` 无结果；`git log -S` 在可见历史里也找不到）。这不是这一批引入的，上一轮可维护性评审也没发现。后果：维护者按这句去找代码会找不到。解决标准：换成实际的 `file_jobs.py`、`TransferHandle.kt`/`FileJob.kt`、`NativeFiles.kt`，或者干脆删掉这串类名。

其余没有找到会让调用者或维护者碰到错误的确定缺陷。

### 3.2 设计取舍

**167-2 `UiActions.kt` 现在怎样（难点一，明显变好）。** 748 行（基线 1,167 行），仍然挂着 `@Suppress("LargeClass")`（`UiActions.kt:34`，detekt 门槛 500）。职责现在能说清：入口分派（`act`/`locate`/`select`/`scrollUntil`）、几条动作路径、两个公共收尾（`finishAction` 在 `:446`，7 处调用；`checkDispatchedValue` 在 `:431`，3 处调用，维甲-4 落实了）、一组"读原目标"的工具（`readOriginal :634`、`awaitAction :664`、`awaitInputFocus :695`、`awaitValue :487`、`invoke :529`）。
`FillSequence` 和 `UiActions` 之间的往返调用**不构成难跟的环**：`UiActions.performAction` 只在 `:218` 新建一个 `FillSequence` 并调 `perform()`；`FillSequence` 回头只调上面那组无状态工具，加上 `finishAction` 和 `ui.postAction.settle`。`UiSelection`、`UiScrollUntil` 也是同一种"带回指针的策略对象"写法（`UiActions.kt:71`、`:79`），模式是一致的。代价：`FillSequence` 依赖 `UiActions` 的 6 个 `internal` 方法，改它们的签名要连带改 fill。我的倾向：保持现状；以后真要再降行数，把"读原目标"那组约 150 行拆成单独的类，`LargeClass` 的压制就能去掉（见第 6 节第 5 件事）。

**167-3 `FillProgress` 用可变 JSON 记三步状态（不难读，但有两处要小心）。** `FillSequence.kt:339-462`。好的地方：最要紧的"这一步发出去没有"（`sent`）被集中管住了。`record()` 一律保留已经存下的 `sent`（`:366`），只有派发闸门的回调 `started()`（`:357`）和按键进度 `withStep()`（`:405`）能把它改成真。这样外面传进来的 JSON 改不了 `sent`，不容易改错。
要小心的两处：（1）`step()` 返回副本（`:355`），`stored()` 返回原件，维护者在副本上 `put` 是静默无效的；（2）超时时报告"已执行到哪"，靠的是 `FillSequence` 里 10 处手放的 `run.remember(result())`（`:111/134/152/165/193/209/214/243/259/305`）。漏放一处，超时回执就会退回到上一个状态，而现有测试不会发现（见 167-5）。这是基线就有的写法，这一批没有变坏。

**167-4 `settle`（难点二，按约定没动，没有变难）。** `UiPostAction.kt:92-166`：7 个参数，循环内 10 个 `break`、1 个 `continue`，加上循环条件一共 12 个出口，和基线相同；压制注解从 4 条减到 3 条（`LongParameterList` 因为调了 detekt 门槛而去掉）。`inspect` 回调是基线就有的（`scroll-until` 在用），fill 的自动补发只是第二个使用者（`FillSequence.kt:284`），没有给 `settle` 加参数。同标题链接降级（`UiPostAction.kt:352-389`）放在分类函数里，不在循环里，而且按维甲-5 把三条规则共同的前提提到了外面（`:355-359`）。`lostFocus` 改成替换表以后（`:443-470`），压制注解没了。我的倾向：合入前不动。

**167-5 `FillSequence` 的编排没有 JVM 测试驱动（证据层面最大的空档；合入后建议）。** 我在测试目录里搜 `FillSequence`，一处都没有。唯一碰到 fill 入口的是 `UiActionsTest.kt:138`，它在 `requireScope` 那一步就被拒绝了，走不到 `FillSequence`。现有测试守的是：
- 纯函数：`relocatedInput`、`relocatedInputVerification`、`requireCurrentInputFocus`（`FocusedInputTest.kt`，134 行）；
- 进度和回执：`FillProgressTest.kt`（510 行）。但这些测试是靠 `FocusedInputFixture.kt:40-59` **手工按顺序复刻** `submitRelocated`/`dispatchSubmit` 的调用来造状态。`FillSequence` 改了调用顺序，这些测试照样会过；
- 轮询规则：`UiPollingTest.kt` 守住了"首读用请求截止、后续用局部截止"。但 `FillSequence` 在每个调用点传的是哪个截止（`:196`、`:327`），没有测试守。

所以维甲-1 说的"九缺-3 的修复可以写出确定的测试"只做到了一半：轮询函数本身有确定的测试，fill 怎么把截止接进去还是没有。自动补发（`performSteps :71-73` 的入口条件、`submitRelocated :277-310`）的正确性，现在只能靠设备记录。真实使用频率见 167-7，这条路径是常走的。两边的代价：给 `FillSequence` 开一个可以替换平台读写的口子，要动 `UiBackend.platform()` 的取法，大约 50 行生产代码加几组测试；不做的话，以后改 fill 只能靠真机回归。我的倾向：合入后第一件做。

**167-6 主机端"变化状态"还剩两份平行的判断（难点三，部分变简单）。** 维问-6b 把 `change` 写进 `--json` 以后，状态词由 `change_state`（`ui_output.py:497-509`）一处决定，`ui_client.py:181-182` 写进 JSON，首行在 `ui_output.py:520` 读同一个值，"同源"做到了。但 `change_summary`（`:512-583`）为了给括号里的说明挑文字，又用 `initial_change_state`、`final_verification`、`effect.state`、`settle` 把同样的条件判断了一遍（`:536-556`）。以后改一条状态规则（比如"核值不同就算 unknown"），要同时改 `change_state` 和 `change_summary` 里对应的说明条件，否则状态词和说明会对不上。我逐条对比了基线 `change_summary`（基线 `ui_output.py:463-532`），新写法在现有分支上和旧写法等价，没有发现行为差异。
删除 `observedControl`、`--via`、任务四类之后，确实少了分支：`borrowed_paste_facts` 整个函数、`observedControl`、`via=` 输出都没了（这一批 `ui_output.py` 的删除行）；任务处置在 `app.py:239-262` 只剩 `partial`/`inspectionFailed` 两种保屏提示和一句"可丢弃任务"。结果状态（完成、未发出、失败、结果未知）和观察状态（unchanged、changed、loading、unsettled，再加上被核值覆盖成的 unknown）的组合本身没有减少，主机端仍要靠 `change_summary` 约 70 行来解释。我的倾向：合入后把两者合成一个函数，同时返回"状态词和说明列表"。

**167-7 自动补发提交：加了多少、守了什么、值不值。**
- 生产代码：`FocusedInput.kt` 里新写的约 50 行（`relocatedInput`、`relocatedInputVerification`、`inputChangedSinceSample`；另外两个函数是从 `UiEffect`/`UiSelection` 搬过来的），`FillSequence.kt` 里约 60 行（`submitRelocated`、`verifiedRelocatedFill`、`dispatchSubmit` 的 `verifiedFill` 参数、`performSteps` 的入口分支、`FilledInput`）。合计约 110 行。
- 测试和样本：`FocusedInputTest` 134 行、`FocusedInputFixture` 60 行、`FillProgressTest` 里和重定位有关的约 75 行，再加契约样本约 100 行，合计约 370 行。整个提交 `3382121` 的产品代码是 +341/-203。
- 守的情形：一种（带 `--submit`，原输入框写入后读不到，同窗同包出现另一个唯一的、已聚焦、值匹配、支持 IME 提交的框），资格条件 8 项左右。
- 真实使用：十六次运行里 25 条 `fill`，有 **7 条**走了这条路（首行带 `submitTarget=`，全部是 Chrome 地址栏，例如 `r9-web-boe-01/.../1795998009759835600-*/child.stdout`），另有 1 条给出了 `next=ime` 提示。这不是"为极少见的情形写了很多"，行数和使用频率相称。代价只在 167-5：它最常走，却最没有测试守。

**167-8 默认归还以后，`DisplayTasks.kt`/`Sessions.kt` 是真变简单了。** `DisplayTasks.kt` 去掉了 `CHECK` 模式、拒绝分支、`opened` 集合和 `recordOpened`（`ActivityLaunch.kt` 随之删掉 `recordOpenedTasks` 约 20 行），四类并成 `rescueTasks`/`disposableTasks` 两组（`DisplayTasks.kt:107-122`）。`source=moved|foreign` 只是一个附在任务上的标签，不参与分支。`Sessions.kt` 这一批的改动其实是维甲-6（`beginAdmission`、`requireSameSession`、`finishPreflight`，`:98-217`），四份开场检查和两段骨架都收成了一份。两处都是真减少，不是换个形状。

**167-9 两端还各写一份的规则（难点四，大部分收掉了）。**
- 已收掉的：按键名、动作编号表、手势上限放进了契约 `vocabulary`/`limits`，由两端测试比对；"回复丢了报结果未知"收成了 `protocol.py:168 request_failure`，5 处调用。剩下的两处 `TransportFailure` 分支（`local_call.py:207`、`local_server.py:160`）和 `file_jobs.py:384` 的 `uncertain` 都有各自的理由（选设备失败不可能已发出业务；服务端要回传"不确定"标记；完成后查询失败本来就是不确定），不算重复。
- 还剩的：`wait` 条件"只能给一种"在主机端（`ui_commands.py:609-615`）和设备端（`UiCondition.kt:26-64`）各校验一遍；观察时长默认 1500 在 `ui_commands.py:104` 和 `UiPostAction.kt:225` 各写一份，设备端读法还不一致（`settle` 用 `optLong` 带默认值，fill/range/reveal 用 `getLong`，见 `FillSequence.kt:196`、`UiActions.kt:145`/`:284`）；原因码文字都在设备端，主机端只按码读，不重复。这些都是小而稳定的规则，不值得为它们专门做一批。

**167-10 测试的增删和质量（难点之外）。**
- 数量：设备端 `@Test` 从 671 个降到 650 个，测试代码 +1,114/-1,814 行；主机端 `androidctl/tests` 收集数从 2,157 个降到 2,107 个，测试代码 +671/-880 行。我实跑的结果是 2,086 通过、21 跳过，耗时 138 秒。实施方报的 Linux 2,137 通过/21 跳过包含 `tools/release/tests`（`pyproject.toml:67-70`），两者对得上。
- 只守实现细节的测试：用两个粗指标看，"整句原因文字相等"的断言从 43 处到 44 处，"次数类"断言从 52 处到 58 处，密度和基线差不多，没有成片新增。新增测试里最像"守实现"的是 167-5 说的那种手工复刻流程的测试。
- 4 组夹具：`ActivityFixture`（117 行）、`KeyFixture`（36 行）、`PointerFixture`（39 行）、`FocusedInputFixture`（60 行），每组被 2 到 5 个测试文件使用，可以注入时钟和回执，好用。`FocusedInputFixture` 的问题见 167-5。
- 真实睡眠：动作和观察层已经没有真实睡眠，全用注入时钟。剩下的 `Thread.sleep(80)`、`Thread.sleep(300)` 在 `DisplayTargetTest.kt:186`、`:240`，是基线就有的会话到期测试，不受统一时钟影响。主机端最慢的是真实子进程测试（`test_workspace.py` 5.6 秒），不是睡眠。

**167-11 "净减约 2,800 行"主要减在样本和测试，产品代码只减了约 800 行。** 按整个文件树统计：Kotlin 产品 20,395 → 19,789 行（-606），Kotlin 测试 19,492 → 18,792 行（-700），Python 产品 11,990 → 11,788 行（-202），Python 测试 28,262 → 28,053 行（-209），指引 1,366 → 1,337 行（-29）。剩下约 1,200 行来自契约样本 JSON（`wire-contract.json` 从 382 KB 降到 352 KB）。拆开看：删除提交 `d309d5d` 一次减掉约 1,030 行产品代码，后面的功能和注释又加回约 240 行（`3382121` +138、`c397d9a` +109，其中约 90 行是 `HiddenApi` 头注释、`6b3fec0` +57）。这不是问题，只是提醒负责人：维护面的缩小主要体现在"少了几块能力和状态"，而不是"代码少了很多"。

### 3.3 证据不足

**167-12 `submitRelocated` 里 `settle` 抛错时会被记到 fill 这一步（把握低）。** `performSteps` 的 `step` 变量在走重定位分支时仍然是 `FILL`（`FillSequence.kt:67-73`）。如果 `ui.postAction.settle` 本身抛出异常，外层 `catch` 会执行 `progress.fail(FILL, error)`（`:78-79`），把错误记到已经写进去的 fill 上。我读了 `settle` 的循环：采样错误和等待错误都在内部吃掉了（`UiPostAction.kt:116-120`、`:136-140`、`:257-267`），只剩 `samples.report` 等收尾代码理论上可能抛。没有找到实际会抛的路径。最小验证：在 `settle` 收尾注入一次异常，看 fill 回执。如果 fill 被改写，就在进 `submitRelocated` 前把 `step` 设成 `SUBMIT`；如果没被改写，就不用管。

### 3.4 可选建议

- **167-13** `awaitFocusedFill`（`FillSequence.kt:312-324`）、`awaitAction`（`UiActions.kt:664-693`）、`selected`（`:569-615`）是三份相似的"读、判、等下一次检查"循环。它们都用整条时限，所以不需要 `pollOriginal`，但可以共用一个准入循环。收益小。
- **167-14** `UiActions.kt:499` 在 `readOriginal` 之前多做了一次 `run.budget.check(readUntil)`，`readOriginal` 自己在 `:644` 也检查，两次重复；无害。
- **167-15** `protocol.py:14 REPLY_JSON_BYTES` 在主机端产品代码里没人用，只在契约测试里被比对（`test_wire_contract.py:494`）。基线就有；要么写一句注释说明"只为对照契约"，要么改由测试直接读契约。
- **167-16** docs `reference/ui.md` 的"实现职责"一段（文件末尾）没提 `FillSequence`/`FocusedInput`，仍然写"UiActions/UiCondition 保动作与条件事实"。

## 4. 实施方说法与事实不一致的地方

没有找到实质性的不一致。核过的几处：
- "Android 65 组、650 个测试"：`@Test` 计数为 650，对得上。
- 主机端测试数：对得上，差的 51 个是发布工具测试（见 167-10）。
- 维甲-2"纯搬移"：`4136edd` 的产品代码是 +494/-494，新功能都在 `3382121` 才加，说法成立。`r9-second-implementation.md:10` 说"selection 专用的平台焦点检查搬回 `UiSelection`"，到 `3382121` 又被移进 `FocusedInput.kt` 供 fill 共用，这是后一个提交的正常演进，不矛盾。
- `r9-cumulative-source-review.md:35` 说"没有发现必须再拆抽象的依据"，和我的结论一致。但那份评审没有指出 167-5 的测试空档。

## 5. 核过没问题的

- 维甲-1：`UiActions.kt`、`UiPostAction.kt`、`FillSequence.kt` 里已经没有直接读系统时钟，期限统一走 `observationDeadline`（`UiBudget.kt:5-9`，6 处调用）。
- 维甲-3：`pollOriginal`（`UiPolling.kt`），3 处调用，有 4 项行为测试。
- 维甲-4、维甲-5、维甲-6：见 167-2、167-4、167-8。
- 维甲-7：`activityLaunchFlags` 删了，`moveExisting` 的校验仍在 `ActivityIntent.kt:31`，没丢；`DisplayTasks.kt:13-15` 补了线程约定的注释。
- 维甲-8：`HiddenApi.kt:19-115` 列出了清单。所有直接做反射的文件（`AccessibilityConnection`、`ActivityLaunch`、`ActivityTasks`、`ClipboardAccess`、`DisplayTasks`、`NotificationOperations`、`WorkDisplay`）都出现在清单里。
- 维甲-9：`COMMAND_FIELDS` 改成"完成／其他"两列（`ui_output.py:38-94`），`open` 的字段只对 `open` 生效。
- 维甲-10：`request_failure`、`is_node_wait_success`（`ui_client.py:689`）。
- 维甲-12：detekt 参数门槛（`android/detekt.yml:11-15`）；`LongParameterList` 压制从基线约 22 处降到产品代码 2 处；全部 `@Suppress` 从 83 处降到 66 处；新增导出任务 `android/Taskfile.yml:21 contract:export`，`AGENTS.md` 同步了。
- 删除之后的残留：产品、指引、契约里搜不到 `--via`、`--any-of`、`--return-tasks`、`--extra`、`observedControl`、`BorrowedPaste`、`openedTasks`/`unknownTasks`/`externalTasks`、补全选项（`session --idle` 和 `--idle` 字样是会话空闲时长，另一回事）。
- 死代码：Kotlin 产品代码里按名字搜不到"声明之外没人引用"的函数（只剩平台回调重写，例如 `GatewayService.dump`、`onServiceDisconnected`）；Python 产品代码里只剩 Typer 命令函数（用装饰器注册）、`is_serving`（重写），以及 167-15。全仓没有 `TODO`/`FIXME`，也没有注释掉的代码。
- 静态检查：ruff 和 mypy（33 个文件）在副本上通过。
- docs `connection.md` 说的到期记录 `rescueTasks`/`disposableTasks` 加 `Omitted` 数量，和 `SessionExpiry.kt:27-31` 一致；`ui.md` 描述的重定位资格和 `FocusedInput.kt` 逐条一致。

## 6. 回答任务第 6 问

**(a) 合入前必须处理的维护性问题：无。** 按"不处理就会在合入后很快出错"的标准，没有一条够格。

**(b) 合入后值得做的前 5 件事（按性价比排）：**
1. 给 `FillSequence` 开一个可以替换平台的口子，补 4 组端到端 JVM 测试：普通提交、重定位补发成功、重定位资格失效、密码。同时守住每个调用点用的截止时间（167-5）。这条路径真实使用率约 28%，现在只能靠真机。
2. docs 清理：删掉或改正 `jobs-files.md:102` 里不存在的类名（167-1）；`ui.md:136-138` 那段重定位资格写得和代码一样细，只留设计理由，指向 `FocusedInput.kt` 和指引；`development.md` 的"本批交付与版本时点"（第 42-51 行）合入后就会过期，届时删掉；补上 167-16。
3. 把 `change_state` 和 `change_summary` 合成一个函数，同时产出状态词和说明（167-6），大约净减 15 行，并消掉两处平行条件。
4. 上一轮挂着的两件小事：`sendAction` 的勾选核对用整条时限而 fill 用观察时间，确认是否有意（`UiActions.kt:373-374`，`awaitValue` 没传 `until`）；`settleMs` 在设备端统一成一种读法（167-9）。
5. 把 `UiActions` 里"读原目标"那组方法（约 150 行）拆成单独的类，去掉 `LargeClass` 压制；`settle` 出口合并照上一轮计划，等有设备回归时一起做。

**(c) 不要再动的地方：** `FillProgress` 对 `sent` 的集中管控；`pollOriginal` 和 `observationDeadline`；`PostActionWindow`；`DisplayTasks` 的两组分法；`Sessions` 的准入骨架；`request_failure`；`COMMAND_FIELDS` 两列表；`HiddenApi` 头部清单（只在升级系统版本时按条更新）；契约里的 `vocabulary`/`limits` 对照；四组测试夹具。

**总问题："发版之前彻底做干净"这一批达到了几成？** 按清单算，接近做满：13 条内部整理和 6 条删除我都在源码里核到了落点，没有发现遗漏或做歪的一条。按"半年后一个人改这份代码难不难"算，大约七到八成：四个难点里，`UiActions` 和两端重复明显变轻，罕见状态和标签变轻（借用粘贴、任务四类、`wait` 两种条件都没了）；`settle` 按约定保持原样；新增的 fill 自动补发集中在一个文件里，职责清楚，但测试守不住它的编排；产品代码只净减约 800 行。**剩下的不值得在发版前再开一批**：第 6 节 (b) 的五件事都不改调用者看得见的行为，其中第 1、5 件最好有真机回归一起做，适合合入后作为日常整理，不该拖住合入。

## 7. 没核到的

- Kotlin 没有编译，detekt、ktlint、lint 的实际结果没核到。死代码和"只在测试里用"的判断靠按名字搜索：没有用到的函数我比较有把握，"只被测试调用的生产函数"可能有漏（同名函数会互相掩盖）。
- 设备端 650 个测试没有实跑；它们是否全部通过，只是实施方这么说。
- 没有逐条比对契约样本的内容，也没有逐条核对原因码表和产生原因码的地方是否一一对应（这些另有助手负责）。
- 主机端没有覆盖率工具（虚拟环境里没装 coverage/vulture），没有按"从未执行的行"找死代码。
- docs 的 `testing/cases.md`、`architecture.md` 只看了这一批的差异，没有全文读。
