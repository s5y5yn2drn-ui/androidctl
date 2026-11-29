# 子评审 155：测试、构建和工具

对象：产品 `89c9675`（`S/r9/prod`，可运行副本 `S/r9/run`），对照基线 `7d5be70` 和第六到第八轮候选。`S` 指评审暂存目录。我的工作目录是 `S/agents18/155/`：`exp/` 是 `S/r9/run` 的副本，用来做"改一处输出会让多少测试失败"的实验；`params.py` 是一个参数计数的粗筛脚本（对 lambda 类型的参数会数少，只当作线索用，正文里的参数数都是我对照源码人工核过的）。设备端没有 Android SDK，Kotlin 测试只读了源码，没有运行。

## 结论（先看这里）

1. **总体上测试是资产，大约七成资产、三成负担。** 主机端测试的替身几乎都放在 RPC 边界上（`local_call.connect_local` 被替换 55 次，`UiClient.call` 35 次，私有函数只被替换 4 次）；断言通过 `parse_result_line`、`body_lines` 按字段读取输出；参数化用得很多（2,157 项用例只来自约 800 个测试函数）。我实测了两处措辞改动，每处只让 2 个测试函数失败，上一轮"收短 scroll-until 首行要改约 30 处断言"的估计现在已经不成立。负担主要集中在设备端：一部分测试断言内部窗口状态和平台查询次数，一部分测试名把一整条裁决写进了名字，还有几个夹具类定义在别的测试文件里、又被契约测试借用。
2. **检查链是干净的。** `ruff check`、`ruff format --check`、`mypy`（包括 `--platform darwin` 和 `win32`）在 Linux 上全部通过。没有 detekt 或 Android lint 的基线文件，lint 设了 `warningsAsErrors`。唯一的问题是 `@Suppress("LongParameterList")` 从基线的 4 处涨到 22 处，每处都配了一句理由注释；这是规则阈值和这份代码的写法长期不合，应该调阈值，而不是继续逐处压。
3. **发版前最值得做的三件事：**
   - (甲，小) 在 `detekt.yml` 里调 `LongParameterList` 的阈值，删掉约 20 处压告警注解和它们的理由注释（§7.2）。
   - (甲，小) 把被别的测试文件借用的 6 个设备端夹具类搬进 `*Fixtures.kt`（§2.3）。这样以后如果用户决定删借用粘贴或 `open` 的启动参数族，删一个测试文件不会连带弄坏 `WireContractTest.kt` 和 `UiReceiptTest.kt`。
   - (甲，小) 修 docs 仓库 `development.md` 里过时的"macOS 仍为未覆盖"，并把"本批交付与版本时点"一节标成合入后删除（§9）。
4. **测试不要在发版前大规模删。** 我估计不降低保护就能删掉的量：主机端约 0.4 千到 0.6 千行（把握中等），设备端约 0.3 千到 0.8 千行（把握低，需要逐条判断）。合计只占测试的 2% 到 3%，和第八轮的判断一致。这类删减放丙类。

---

## 1. 规模和它保护了什么

### 1.1 总量

| 部分 | 基线 `7d5be70` | `fb75afc` | `409e853` | `89c9675` | 用例数 |
| --- | --- | --- | --- | --- | --- |
| 主机端测试（`androidctl/tests`） | 16,775 行 | 25,507 | 28,023 | 28,262 行 | 2,157 项（Linux 上 21 项跳过） |
| 设备端测试（`android/app/src/test`） | 4,622 行 | 16,742 | 18,584 | 19,506 行（含 Java 桩） | 671 个 `@Test` |
| 共享契约 `contract/wire-contract.json` | — | — | — | 9,061 行 | 两端都读 |
| 设备端测试资源 `ref-repair-pools.json` | — | — | — | 1.4 MB，21 个录制样本 | 1 个测试 |
| 发布工具测试 `tools/release/tests` | 773 行 | 未变 | 未变 | 773 行 | 51 项，0.7 秒 |

和主代码相比，主机端测试是主代码（11,990 行）的 2.36 倍，设备端是主代码（20,395 行）的 0.96 倍。基线以来测试净增 27,928 行减 1,557 行，几乎全是新增。增长主要发生在第六轮（主机端 +8.7 千行，设备端 +12.1 千行），之后三轮每轮只增 1 千到 2 千行。

### 1.2 主机端最大的 10 个测试文件

| 文件 | 行 | 用例 | 测的是什么 | 抽读结论 |
| --- | --- | --- | --- | --- |
| `test_observation_files.py` | 2,240 | 200 | 动作或读取之后观察正文的保存、打印、截断，附件解码 | 抽读 8 个，都是"给一个设备结果，看打印和落盘"，属于行为；不过同一段 10 行的调用模板重复了 27 次 |
| `test_result_output.py` | 1,784 | 188 | 首行和后续行的呈现 | 抽读 6 个，5 个按字段断言；`:369`、`:406` 两处是整行逐字比较 |
| `test_wire_contract.py` | 1,598 | 201 | 消费设备产出的样本 | 见 §4；其中约 120 条断言检查的是样本自身的值，而不是主机怎么消费它 |
| `test_ui_arguments.py` | 1,273 | 287 | 命令行参数到发出的请求，以及本地拒绝 | 全是边界行为，参数化密集，写得好 |
| `test_ui_view.py` | 1,236 | 108 | 界面树的阅读投影和打印 | 用 `body_lines` 和 `one_line` 按属性断言，属于行为 |
| `test_jobs.py` | 1,137 | 72 | shell 作业 | 行为；替身放在 `JobClient.call` |
| `test_ui_delivery.py` | 948 | 26 | 交付和文件 | 行为 |
| `test_cli_arguments.py` | 926 | 184 | 全局参数和帮助文字 | 有 8 处断言帮助文字里的半句话（`:679-687`） |
| `test_history.py` | 893 | 40 | 历史目录配额和权限 | 行为；带 Windows 专属分支 |
| `test_daemon_startup.py` | 867 | 34 | 守护进程启动竞争 | 真实进程，最慢的一批 |

**断言行为还是实现。** 主机端按我的抽读估计，约 85% 到 90% 断言的是行为（给定命令行或设备结果，看退出码、首行字段、落盘文件），约 10% 到 15% 断言实现细节。实现细节主要是三类：契约测试里检查样本自身的值；`monkeypatch` 把某个内部函数换成 `pytest.fail`，用来证明"没有走那条路"（例如 `test_observation_files.py:74-78`、`:153-157`，这类断言表达的其实是一条真实的要求，可以留着）；`test_reason_codes.py` 对源码做正则扫描。

**断言整句文字的有多少。** 主机端一共 4,435 条 `assert`：
- 字面量长度在 40 字以上的断言 37 条；
- 形如 `"cmd: done; …"` 的首行字面量 23 处（`test_wire_contract.py` 12 处，`test_result_output.py` 9 处）。其中契约测试的 12 处是先过 `parse_result_line` 再按字段比较，不受字段顺序影响，但字段一增一减仍然要改；
- 对 `result.reason` 整句做等值比较的 35 处。

**实测。** 在副本 `S/agents18/155/exp` 里做了两个改动，只跑相关的 11 个测试文件：
1. 把 `scroll-until` 找到目标时的首行收短，去掉 `direction`、`container` 和 `match` 里除 `complete` 以外的字段（这就是待办第 5 项要做的）。结果失败 2 个测试函数、5 个用例：`test_result_output.py::test_found_scroll_keeps_scope_facts_without_expanding_the_matched_node_text`，以及 `test_wire_contract.py::test_scroll_until_real_wire_keeps_search_and_step_facts` 的 4 个参数。要改的断言大约 12 行。
2. 在第 1 项的基础上，再把"结果未知"首行的建议句 `Do not repeat automatically` 改成 `Do not retry automatically`。结果只多失败 2 个用例：`test_fill_without_device_step_results_keeps_compound_unknown_output`，以及契约样本 `coordinate-pending-at-expiry`。

命令：`cd S/agents18/155/exp && PYTHONPATH=$PWD/androidctl/src S/r9/venv9/bin/python -m pytest androidctl/tests/test_result_output.py androidctl/tests/test_wire_contract.py … -q -p no:cacheprovider`。结论：主机端已经不是"改一句措辞碎一片"了。待办第 5 项要改的测试量很小，主要落在上面这两个函数里。

### 1.3 设备端

最大的文件依次是 `WireContractTest.kt`（2,094 行）、`ActivityLaunchTest.kt`（1,320 行，43 个测试）、`UiDeliveryTest.kt`（779 行）、`UiOutcomeTest.kt`（682 行）、`UiConditionTest.kt`（644 行）、`UiScrollUntilTest.kt`（598 行）、`WorkerConnectionTest.kt`（572 行）、`BorrowedPasteTest.kt`（548 行）、`SessionsTest.kt`（536 行）、`PostActionFactsTest.kt`（482 行）。

粗分一下：有 453 个测试（约 14.3 千行）通过命令级的夹具，最终断言 `run.response()` 或 `execute()` 的结果 JSON，算是"命令行为"层；另外 218 个测试（约 5.0 千行）直接测内部类（`UiSemantics`、`Sessions`、`UiRefs`、`UiTreeBudget` 等）。后一类对内部怎么拆类是敏感的，但它们多数测的是纯函数（例如节点投影、选择器），重构时一般不会碰，可以接受。

真正钉住实现的有下面两类：
- **平台查询次数。** `ActivityLaunchTest.kt` 里有 46 条形如 `assertEquals(1, fixture.promptReads)` 或 `fixture.liveReads` 的计数断言（例如 `:259`、`:331`、`:347`、`:598`）。其中"`starts` 必须是 1、不能重复启动"保护的是真实行为；但"权限对话框读了几次""实时任务读了几次"保护的是轮询策略。将来只要调一下轮询节奏，这些断言就会挂，而调用者看到的东西不会变。
- **内部窗口状态。** `PostActionFactsTest.kt:43-60` 直接断言 `PostActionWindow(0, 1500, 4250, …).collectionUntil == 4250`、`canStart(1600)`、`until == 3500`。第八轮已经指出过，这一轮没有动。待办第 3 项（`UiPostAction.kt` 的 `navigationSettlement` 一带）会碰到同一个文件里的 `linkFocusAndSearchFocusLoss…` 测试，到时候顺手按外部结果改写成本最低。

设备端长字面量的情况：`assertEquals("…40 字以上…", …)` 24 处，`.contains("…25 字以上…")` 43 处，取 `reason`/`message` 做断言的约 124 处。例如 `DeviceWakeTest.kt:51,71,178`、`UiActionTest.kt:61`、`ShellProtocolTest.kt:77`。

---

## 2. 重复、参数化和测试辅助代码

### 2.1 主机端：参数化已经很充分

参数化写得很多：`test_ui_arguments.py` 一个文件就有 45 处 `parametrize`。我没有找到"同一个场景换个参数再抄一遍"的大块重复。最明显的重复是调用模板：`deliver_and_print(result, observation(...), None, View(), time.monotonic() + 3, command=…, invocation=…, context=CliOptions(None, "task", …, workspace_root=tmp_path), paths=ui_client.DeliveryPaths())` 在 6 个文件里出现了 38 次（`test_observation_files.py` 一个文件就有 28 次），每次 10 到 12 行，其中 8 行完全一样。

- **建议（甲，小）**：给 `ui_test_support.py:67` 的 `deliver_and_print` 加上默认参数（`png=None`、`view=View()`、默认时限、`paths=DeliveryPaths()`、`invocation` 从 `command` 推出来），调用处只写不一样的那部分。
- **收益**：约减 200 到 250 行；以后 `deliver` 加一个参数时，只改辅助函数一处，不用改 38 处。
- **风险**：只碰测试；跑现有测试即可。

### 2.2 测试辅助代码：每端各一套，没有并行的两套假设备

- 主机端：`ui_test_support.py`（302 行，结果行和正文的解析、节点构造）、`file_test_support.py`（127 行，唯一一个文件传输假设备 `Device`，各测试通过子类覆盖其中一个方法）、`connection_test_support.py`（68 行）、`pairing_test_support.py`（185 行，假 Gateway）、`certificate_test_support.py`（45 行）。没有两套并行的替身。
- 设备端：`UiTestSupport.kt`（148 行，节点和树的构造）、`SessionTestSupport.kt`、`JsonTestSupport.kt`、`NotificationFixtures.kt`，加上两个平台桩（`android/os/SystemClock.java`、`android/icu/lang/UCharacter.kt`）。同一种会话准备的写法 `Sessions({ 0L }) { }` 加 `openForTest(SessionOwner("pair", "task", "host"))` 在 21 处各写一遍，重复量不大，不值得动。

### 2.3 夹具定义在别的测试文件里，又被别的测试借用

| 夹具 | 定义在 | 被借用于 |
| --- | --- | --- |
| `ActivityFixture`（约 25 个可调字段） | `ActivityLaunchTest.kt:20` | `WireContractTest.kt` |
| `PasteFixture`（约 20 个可调字段） | `BorrowedPasteTest.kt:375` | `UiReceiptTest.kt` |
| `KeyFixture` | `KeySequenceTest.kt:13` | `FillProgressTest.kt`、`WireContractTest.kt` |
| `PointerFixture` | `PointerGestureTest.kt:13` | `AppInputTest.kt`、`WireContractTest.kt` |
| `RebuiltControlFixture`、`FocusedInputFixture` | `UiEffectTest.kt:10,57` | `WireContractTest.kt` |

- **现状**：测试文件之间形成了隐含依赖。删掉或重写 `BorrowedPasteTest.kt`，`UiReceiptTest.kt` 就编译不过；删掉 `ActivityLaunchTest.kt`，契约导出也会断。
- **建议（甲，小）**：把这 6 个类原样搬到 `ActivityFixtures.kt`、`InputFixtures.kt` 等文件，不改内容。
- **收益**：不减行数，但能消掉一类"删一个测试文件连带别处编译失败"的问题。这正好和冻结四块的去留有关：如果用户决定删借用粘贴或 `open` 的启动参数族，要删的测试边界会一眼看清。
- **风险**：零行为影响；需要在有 Android SDK 的机器上跑一次 `task android:quality`。

另外，夹具的可调字段数（`ActivityFixture` 约 25 个，`PasteFixture` 约 20 个）基本就是对应生产流程的分支数，这也是这两块复杂度的一个直接量度（见 §6 的表）。

---

## 3. 为评审而写的测试和实现细节测试

我在测试名和注释里搜了评审代号（`取-`、`R8`、`review`、`finding`），没有搜到。`Review dynamic reason code` 那几处是 `test_reason_codes.py` 的失败提示语，不是代号。测试名的长度：主机端中位数 60 个字符，最长 82；设备端中位数 61，最长 92。很多名字把一整条裁决写了进去，例如 `missingActualTopWrongFullUidSameUidOtherPackageAndInvisibleTasksCannotConfirm`、`productionLaunchBindsTheResolvedAliasBeforeDispatchWithoutChangingTheImplicitRequest`。名字长本身不是问题。问题在于这样的测试和某一条规则一一对应：规则一旦被推翻，只能整条删掉，没法复用。

判断标准是"合理重构而行为不变时会不会挂"。按这个标准，最典型的 10 处是：

| # | 位置 | 钉住的东西 |
| --- | --- | --- |
| 1 | `androidctl/tests/test_reason_codes.py:19-31`（`KOTLIN_FORWARDED`） | 用 Kotlin 源码里的**原样表达式文字**做白名单，例如 `'artifact.issue.getString("code")).apply {'`、`"limits.first()"`、`"it"`。只要在 `UiDelivery.kt` 里改一个局部变量名，或者把 `.apply {` 挪一行，这个测试就会挂 |
| 2 | `test_reason_codes.py:111-165` | 用正则解析 Kotlin 的 `Rejected(`、`"code" to`、`put("code",`，还专门对 `NetworkGateway.kt` 的 `val rejection = when {` 一段做逐行匹配（`:151-165`） |
| 3 | `PostActionFactsTest.kt:43-60` | `PostActionWindow` 的 `collectionUntil`、`until`、`canStart` |
| 4 | `ActivityLaunchTest.kt` 共 46 处 | 平台查询次数（`promptReads`、`liveReads`、`preparations`、`observations`） |
| 5 | `ClipboardTest.kt:52,58` | 内部调用顺序 `listOf("write", "read", "admission")` |
| 6 | `WorkerConnectionTest.kt:164,168,328` | 绑定调用次数（这里一部分保护的是"不重放请求"这条真实行为，只能部分算） |
| 7 | `test_wire_contract.py:1183-1256` | 一个参数化测试里有 11 个 `if name == …` 分支，按样本名断言样本自身的值（`refs == ["inside"]`、`"4 bytes of trailing data" in issue["message"]`） |
| 8 | `test_wire_contract.py:912-963` | 同上，断言 `baselineAgeMs == 500`、`baselineComputedAtMs == 1500`，这些都是 Kotlin 测试时钟的产物 |
| 9 | `DeviceWakeTest.kt:51,71,178`、`UiActionTest.kt:61` | 整句原因文字 |
| 10 | `test_cli_arguments.py:679-687` | 帮助文字里的半句话 |

**总量估计**：主机端约 150 到 250 条断言属于这类，其中契约测试的样本值断言约 120 条（见 §4），设备端约 200 到 300 条（计数断言、整句原因文字、内部窗口状态）。它们分散在测试里，不集中在某几个文件，所以"删掉几个文件"解决不了。

---

## 4. 契约测试

**结构。**
- 设备端 `WireContractTest.kt` 由 `generateContract`（`:61`）组装 24 个段落：`raw` 加上它的生产投影 `projected`、`nodeEncoding`、`captures`、`actionResults`（66 个样本）、`waitResults`（16 个）、`pasteResults`（9 个）等。然后 `compareContract`（`:149`）把结果和仓库里审过的 `contract/wire-contract.json` 比较：按样本名匹配，忽略对象键的顺序，区分布尔值和数字。设了 `ANDROIDCTL_CONTRACT_OUTPUT` 时就导出候选文件，并故意让测试失败（`:138` 的 `exportCandidate`）。
- 主机端 `test_wire_contract.py` 读同一份 JSON：每个样本先过 `Result.model_validate`，再走 `ui_output.result_line`；然后和手写的期望表比较（`COMPOUND_EXPECTED` 40 行、`ACTION_EXPECTED` 45 行、`WAIT_EXPECTED` 30 行、`FILE_FAILURE_EXPECTED` 28 行、`OPEN_ACTIONS` 18 行，其余几张表合计约 45 行）。`test_named_sample_coverage_is_exact`（`:452`）要求两边的样本名完全一致。

**样本是生产代码产生的，还是测试里手拼的？两者都有。**
- 最外层的序列化都走生产代码：`UiRun.response()`、`UiWait.start`、`FillProgress.result()`、`UiEffect.apply`、`ShellProtocol`、`UiDelivery`。所以"字段在 JSON 里叫什么、放在哪一层"是真正由生产代码保证的。
- 但动作级的编排是测试里按自己的顺序手工串起来的。例如 `resultContextSamples`（`:1733-1810`）手工依次调用 `run.begin` → `progress.started` → `progress.record` → `PostActionObservation(...).appliedTo(UiEffect.apply(...))`；`keyResults`（`:1290-1337`）把 `"textLength" to 2` 作为 `data` 直接塞进去。整个文件里有 `run.begin(` 13 处、`run.remember(` 27 处、`outcome(` 20 处，`UiActions` 本身只出现 3 次。
- 所以契约能防住"序列化形状走样"和"主机端消费走样"，防不住"`UiActions` 实际调用这些部件的顺序或参数和测试里串的不一样"。后者只能靠 `UiActionsTest.kt` 这类测试和真机。这是有意的取舍（真机之外跑不了无障碍服务），但 `contract/README.md` 里"Wait responses use the production `UiWait` result owner"这类说法容易让人以为样本全部是端到端产生的。**建议（甲，小）**：在 `contract/README.md` 里加一句，说明动作样本的步骤是测试编排的。

**加一个回执字段要改几处。**
1. Kotlin 生产代码 1 处。
2. 重新导出 → 人工审 diff → 替换 `wire-contract.json`。这一步是自动产生的。
3. 如果这个字段进首行：`ui_output.py` 1 处；再看哪些样本带这个字段，就要改 `ACTION_EXPECTED`、`WAIT_EXPECTED` 这类表里对应的期望首行。因为 `assert_json(parse_result_line(expected), parse_result_line(actual))` 比较的是整行解析后的全部字段，多一个字段就不相等。
4. 主机端呈现测试 0 到 1 处。

合计 3 到 5 处，其中第 3 步是主要的手工成本，和第八轮的结论一致。

**可以减的地方（丙）。** 主机端契约测试里约有 122 条断言直接读 `result.data[...]` 或 `predicate[...]`，另有 37 个 `if name == …` 分支。`result` 是由样本 JSON 原样解析出来的，`assert_json(case["response"], model_dump(...))` 已经证明解析没有丢信息，所以这些断言检查的实际上是"样本里写的是不是这个值"。它们唯一的作用，是在别人重新导出并接受了一个语义变了的样本时，再拦一道。如果把它们收成"每个样本一句话说明它演示什么，再加主机端真正的消费断言"，大约能减 80 到 150 行，并去掉按名字分支的写法。但要逐条判断哪些是在守样本语义，发版前不划算。

**Kotlin 的自测。** `WireContractTest.kt:30-58` 测比较函数本身（多出段落、样本重名、顺序无关），主机端对应的是 `:463-497`。量很小（约 60 行），留着。

---

## 5. 可以删减的测试（总表）

| 项 | 和哪个保留的测试重复，或者为什么不值得保护 | 估计行数 | 把握 | 类别 |
| --- | --- | --- | --- | --- |
| `deliver_and_print` 调用模板（§2.1） | 不是删测试，是去掉重复参数 | 200 到 250 | 高 | 甲 |
| 契约测试里的样本值断言和按名分支（§4） | 已经被样本往返比较和 Kotlin 的 `compareContract` 覆盖 | 80 到 150 | 中 | 丙 |
| `ActivityLaunchTest.kt` 里只守轮询次数的计数断言 | 保留 `starts`、`preparations` 这类守"不重复启动"的；删掉 `promptReads`、`liveReads` 中只守轮询节奏的 | 约 30 行断言，不减测试数 | 中，需要逐条看 | 丙 |
| `PostActionFactsTest.kt` 的内部窗口断言 | 改写成断言 `settle()` 的外部结果，不减行数 | 0 | 高 | 丙（待办第 3 项碰到时顺手做） |
| 墓碑测试（"已删的选项必须被拒绝"），例如 `test_ui_arguments.py:422` | 选项不存在时 Typer 本来就会拒绝；但它也防止别人把选项误加回来，作用很小 | 约 30 到 60 | 中 | 丙 |
| 设备端单测里对 JSON 字段存在与否的重复断言（契约样本已经覆盖） | 第八轮估计 300 到 800 行；我抽读了 `UiOutcomeTest.kt` 的 5 个测试，确实有这种重复，但每个测试同时也断言了别的东西，只能删其中几行 | 300 到 800 | 低 | 丙 |

**合计**：主机端约 0.3 千到 0.5 千行（加上模板去重约 0.5 千到 0.7 千），设备端约 0.3 千到 0.8 千行，占测试的 2% 到 3%。**我不建议在发版前大规模删测试**：收益只是行数；设备端那部分要在有 SDK 的机器上逐条判断并跑测试，出错的代价是悄悄少了保护。只有 `deliver_and_print` 去重和 §2.3 的夹具搬家值得发版前做。

---

## 6. 冻结的四块和 `open` 启动参数族在测试里的成本

给负责那几块的子评审和用户裁决时参考。行数是我从文件、测试名和样本里量出来的上限估计，不是删掉以后的实测。

| 块 | 测试里的直接成本 |
| --- | --- |
| 借用粘贴 | `BorrowedPasteTest.kt` 548 行（20 个测试）、`PasteFixture` 被 `UiReceiptTest.kt` 借用、`pasteResults` 9 个样本（格式化后 738 行 JSON）、主机端 `test_wire_contract.py:1349-1415` 和 `test_input_keys.py`、`test_text_input.py` 中约 20 处 |
| `open` 启动参数族 | `test_activity_intents.py` 429 行；`ActivityLaunchTest.kt:850-1320` 约 470 行（`typedValues…`、`builderUses…`、`standardSend…`、`floatingText…`、`sameResolvedMime…` 等 12 个测试）；`OPEN_ACTIONS` 期望表 18 行 |
| 自动重连和 60 秒例外 | `WorkerConnectionTest.kt` 572 行（16 个测试），其中至少 4 个专门针对 60 秒和自动重连的资格（`automaticConnectionsNeedMoreThanSixtySeconds…`、`manualAndReadyConnectionsRegain…` 等） |
| 原因码码表 | `test_reason_codes.py` 191 行，属于 §3 的第 1、2 项；如果表保留，这个扫描测试的白名单写法是最脆的一处（见丙-3） |

---

## 7. 构建和检查链

### 7.1 任务结构

- `task quality` = `android:quality`（Gradle `qualityCheck` = `ktlintCheck` ×2 + `detektMain` + `detektTest` + `lintDebug` + `testDebugUnitTest`）+ `python:quality`（`ruff check`、`ruff format --check`、`mypy`、`pytest`；pytest 的 `testpaths` 已经包含 `tools/release/tests`）。
- `task ci` = 上面的内容 + `mypy --platform linux` + `mypy --platform darwin`。
- 耗时：主机端 pytest 约 3 分钟（主评审实测）。最慢的是真实进程测试：`test_cli_process.py` 的 4 个测试各 2.2 到 4.6 秒，`test_connection_lifecycle.py::test_connect_tries_other_addresses…` 3.6 秒，其余都在 1.3 秒以下。我跑的 6 个连接和进程类文件共 170 项，用了 34 秒。mypy 冷启动 11 秒。Android 部分这里跑不了，时长不明（需要看 CI 日志）。
- 结构清楚，适合单人维护。根目录 `Taskfile.yml` 57 行，两个子 Taskfile，没有多余的层。

### 7.2 静态检查配置

- **ruff**：选了 `E F I B SIM C4 UP PT` 加几条 RUF，测试目录只放开了 `ARG001` 和 `S101`，合理。实测 `All checks passed!`，94 个文件格式都对。
- **mypy**：`disallow_untyped_defs`、`warn_unreachable`、`warn_return_any` 等都开着，接近 strict。实测在 linux、darwin、win32 三个平台下 33 个源文件全部通过。测试目录不做类型检查，对测试来说可以接受。版本固定在 1.10.1（2024 年的版本），`constraints-ci.txt` 里写着"保持已验证的 mypy 基线"。升级放丙类。
- **detekt**：`buildUponDefaultConfig`；`detekt.yml` 只有 46 行，关掉了 `TooManyFunctions`、`MaxLineLength`、`ReturnCount`、`ThrowsCount`、`WildcardImport`，`LargeClass` 的阈值调到 500，测试目录排除了 `LongMethod`、`LongParameterList`、`MagicNumber`。**没有基线文件**（`find -iname '*baseline*'` 为空），这一点很好。
- **Android lint**：`checkAllWarnings`、`warningsAsErrors`、`checkDependencies`；`lint.xml` 只对 BouncyCastle 的 jar 忽略两条，理由写清楚了。
- **ktlint** 1.3.1，配置是默认的。

**`@Suppress` 全量统计（设备端主代码，共 79 处；测试 1 处）：**

| 种类 | `89c9675` | 基线 | 判断 |
| --- | --- | --- | --- |
| `LongParameterList` | 22 | 4 | **规则和写法长期不合**，见下 |
| `DEPRECATION` | 19 | 14 | 平台 API 弃用，合理，逐处压是对的 |
| `CyclomaticComplexMethod` | 11 | 10 | 基本没涨；对应的是真实的复杂函数（`UiPostAction.kt:95`、`UiRefRepair.kt:88`、`NodeFacts.kt:69`），应该逐处保留，作为复杂度提示 |
| `MagicNumber` | 10 | 5 | 坐标四元组、协议偏移量，合理 |
| `UnreachableCode` | 6 | 5 | 5 处在 `UiCondition.kt:141-232`，因为 SDK 的 JSON 桩和真实 JSON 的可空性不一致，合理 |
| `LongMethod`、`LargeClass` | 3、2 | 1、1 | `UiActions.kt:29`（1,167 行）、`UiBackend.kt:19`（694 行）、`UiPostAction.kt:95`。这三处是真实的规模信号，应该保留 |
| 其他（`LoopWithTooManyJumpStatements`、`ComplexCondition`、`SpreadOperator`、`SwallowedException`、`MatchingDeclarationName` 等） | 13 | 9 | 零散，合理 |

**甲-1（小）：`LongParameterList` 应该调阈值，不要再逐处压。**
- **现状**：22 处中有 18 处是本候选新加的，每处都配了一句理由注释，例如 `UiDelivery.kt:151` 的 "Install ref history at the same available-tree and lease boundary"、`KeySequence.kt:47`、`UiActions.kt:568,863,909,932,1016`。我人工核对了几处的参数个数：`releaseDisplayTasks` 6 个、`SystemActions.keys` 6 个（其中 3 个带默认值）、`UiPostAction.settle` 7 个（4 个带默认值）、`KeySequence` 构造函数 8 个（3 个带默认值）、`LiveTaskFact` 10 个。全部在 6 到 10 之间，而且大量带默认值。detekt 的默认阈值是函数 6 个、构造函数 7 个，这份代码"把边界显式传进去"的写法（时钟、平台回调作为参数）天然会超过它。
- **建议**：在 `detekt.yml` 里设 `LongParameterList: functionThreshold: 8, constructorThreshold: 10, ignoreDefaultParameters: true`，然后删掉不再触发的注解和注释。保留 `ActivityTasks.kt:12` 的 `LiveTaskFact` 这类超过新阈值的。
- **收益**：去掉约 18 到 20 行注解和约 20 句理由注释。理由注释里有几句是"保留已评审的…"式的（`UiRefRepair.kt:88,137` 的 "reviewed eligibility gates"、"reviewed total pixel-distance tolerance"，不过这两处是 `CyclomaticComplexMethod` 和 `MagicNumber`，不在这次调整范围内）。另一个收益是以后加参数不必再写理由。
- **风险**：只影响静态检查；需要在有 SDK 的机器上跑一次 `detektMain` 确认没有新告警。
- **反方意见**：阈值确实指出了 `UiActions.kt` 那几个 7 参数私有函数的耦合。但逐处压告警已经让这个提示失去了作用，调阈值不比现在更差。

### 7.3 跳过的测试

Linux 上的 21 项跳过全是平台专属，用 `skipif(sys.platform …)` 写：Windows 的 DACL 修复、打开句柄的闸门、备用数据流（ADS）、盘符相对路径、共享句柄、创建描述符（`test_history.py:225,257,576,662`，`test_user_files.py:160,272,282`，`test_cli_process.py:192,231`，`test_file_cleanup.py:294`，`test_result_output.py:1780`，`test_ui_arguments.py:773`）；Windows 上反过来跳过 1 个 POSIX 权限测试（`test_history.py:286`）。CI 的 Windows 作业会跑前一类，所以覆盖不缺。

依赖真实时间的地方：`time.sleep` 有 14 处，都是 0.01 到 0.05 秒的轮询等待（`test_daemon_startup.py:437,641,696`，`test_cli_process.py:180`）。真实端口和 TLS 用在约 20 个文件里（本机回环）。我这次运行没有遇到不稳定的情况，但 `test_cli_process.py:329` 有 `release.wait(30)` 这类长超时，在慢机器上会拖长失败时间，不会造成误报。

---

## 8. CI（`.github/workflows/quality.yml`）

- **平台**：主机端 pytest 跑在 ubuntu-24.04（Python 3.12 和 3.14）和 macos-15-intel（3.12）上；Windows 2022 跑 `task python:ci`（lint、mypy 三平台、pytest）；Android 只在 Windows 2022 上跑 `task android:quality`，再用临时生成的签名密钥跑一次 `task release:pypi`。
- **做不到的**：设备端测试只有 JVM 单测；没有模拟器或真机，也没有 `connectedAndroidTest`（`enableAndroidTest = false`）。这是有意的，真机检查写在 docs 仓库的 `testing/cases.md` 里，由用户手工做。另外 Linux 和 macOS 上的 Gradle 路径（`Taskfile.yml` 里的 `./gradlew` 分支）在 CI 里从来没跑过。维护者本人用 Windows，所以影响很小（丙）。
- **小问题（甲，小）**：`pyproject.toml` 的 classifiers 只写了 Python 3.12，而 CI 也测 3.14。这只是 PyPI 页面上的元数据，不属于命令行行为。
- **发布工具**：`tools/release` 共 658 行，基线以来没有改过，加上 51 项测试（0.7 秒）和 141 行的 README。它分 `release:android`、`release:pypi` 两个任务，会检查源码目录是干净的、APK 的成员、sdist 和 wheel 的元数据，并在隔离环境里安装做冒烟测试，不自动发布。对一个单人项目来说相称，不必动。

---

## 9. 给维护者的文档

- `AGENTS.md`（候选版本）：环境（Python 3.12、conda 可选、Task、JDK 21、SDK 36、NDK 版本号写在 `gradle.properties` 里）、命令、契约重新导出都写到了；导出命令同时给了 PowerShell 和 POSIX 两种写法（候选比 `/home/user/androidctl` 里的旧版多了 POSIX 写法和一句"新原因码要登记"）。一个新维护者照着做，能搭好环境、跑通测试、完成契约导出。缺两点：
  - `build-tools` 没写版本。CI 装的是 `35.0.0`，`tools/release/android_release.py:67-99` 会选最高的版本。建议写上"任意 35 以上"或者写明 CI 用的版本（甲，小）。
  - 没说"导出会以测试失败结束"时失败消息的原文是什么。现在只写了 "intentional test failure saying the candidate was exported"，基本够用。
- `README.md` 的 Development 一节只指向 `AGENTS.md` 和发布说明，合理。
- docs 仓库的 `development.md`：
  - 第 34 行"macOS 仍为未覆盖"已经过时。CI 有 `macos-15-intel` 的主机端 pytest，真正没覆盖的是 macOS 上的 Android 构建和真机。建议改成"macOS 只在 CI 里跑主机端测试"（甲，小）。
  - "本批交付与版本时点"一节（6 条）是这一批的流程说明，合入以后会全部过时，第 4 条还写着"中间提交允许不可构建"。建议合入时删掉，或者移到任务记录里（甲，小）。
  - "测试按可观察行为归属，不在三层重复同一断言"这条规则只做到了一部分（§4、§5），这一点不必改文档。
- `contract/README.md`（79 行）信息很全但写得很密。建议补一句"动作样本的步骤由测试编排"（§4）。

---

## 10. 核对过、写得好、不要动的地方

- 主机端测试的替身放在 RPC 边界上（`connect_local`、`UiClient.call`、`JobClient.call`），私有函数只被替换 4 次，几乎不碰私有属性。所以主机端内部重构很少会弄坏测试。
- 主机端的结果解析辅助（`ui_test_support.py:12` 的 `parse_result_line`，`body_lines`、`one_line`）让断言按字段写。实测两处措辞改动各只碰 2 个测试函数。
- `test_ui_arguments.py`（287 项）和 `test_cli_arguments.py`（184 项）从命令行参数一路测到发出的请求和本地拒绝，参数化密集，是这套测试里性价比最高的部分。
- 契约的比较规则（按名字匹配、忽略键的顺序、区分布尔和数字、两边样本名必须完全一致）是对的，最外层的序列化确实走生产代码。
- `ref-repair-pools.json`（1.4 MB，21 个录制样本）是真实界面上录下来的 ref 修复回归数据，不容易重新制造，应该保留。如果嫌 diff 难看，可以加 `.gitattributes` 把它标成 `-diff`（丙）。
- 没有 detekt 或 lint 基线文件；lint 设了 `warningsAsErrors`；ruff 和 mypy 接近 strict 并且干净。
- 发布工具和它的测试与项目规模相称，基线以来没有膨胀。

---

## 11. 丙类清单（合入以后再做）

- **丙-1**：契约测试主机端的样本值断言和 37 个按名分支，收成"样本说明加消费断言"，约减 80 到 150 行。放以后的原因：要逐条判断哪些在守样本语义。
- **丙-2**：`ActivityLaunchTest.kt` 里只守轮询节奏的计数断言改成断言外部结果。放以后的原因：需要设备端测试环境，收益是将来调轮询时少改测试。
- **丙-3**：`test_reason_codes.py` 的 Kotlin 扫描。如果原因码表保留（这由负责码表的子评审和用户决定），可以把"每个动态表达式都要按源码原文登记"（`KOTLIN_FORWARDED`）换成按函数名或文件登记，或者在 Kotlin 侧给转发点加一个 `forwardCode(...)` 包装函数，扫描只认这个名字。收益是重构时不会因为改了变量名就挂。放以后的原因：取决于码表的去留，而且要改生产代码的写法。
- **丙-4**：`PostActionFactsTest.kt` 的内部窗口断言，改成断言 `settle()` 的外部结果。待办第 3 项碰到这个文件时顺手做最便宜。
- **丙-5**：设备端单测和契约样本之间对 JSON 字段存在与否的重复断言，约 300 到 800 行，把握低。
- **丙-6**：mypy 从 1.10.1 升级；Linux 上跑一次 Android 的 CI 作业；`ref-repair-pools.json` 加 `-diff`。

---

## 12. 总体评价

对一个单人维护者来说，这套测试和检查**约七成是资产、三成是负担**。

资产在于：主机端测试的边界选得对，断言基本按字段写，参数化充分；改措辞、改首行的成本已经降到只涉及一两个测试。检查链严格而且干净，没有基线文件，也没有积压的告警。契约机制能防住两端序列化走样。

负担在于三点。第一，设备端有约两三百条断言守的是轮询次数、内部窗口状态和整句原因文字。第二，测试名和规则一一对应，规则被推翻时测试只能整条删。第三，几处结构上的隐含依赖：夹具跨文件借用；原因码扫描按源码原文登记；契约样本的步骤由测试编排，却容易被当成端到端产出。总量上，测试不是"太多"，而是"每加一条规则就固定在 3 到 7 个文件里加测试"。这是规则数量的问题，不是测试写法的问题：减规则（冻结四块的去留）比删测试更能减负。

**发版前最值得做的三件事**：
1. 调 `LongParameterList` 阈值，删掉约 20 处压告警（甲，小，§7.2）。
2. 把跨文件借用的 6 个夹具类搬进 `*Fixtures.kt`（甲，小，§2.3）。这能为冻结四块的删减决定扫清测试侧的连带。
3. 修 `development.md` 的过时句子，并把批次流程一节标成合入后删除；顺手给 `deliver_and_print` 加默认参数（甲，小，§9、§2.1）。
