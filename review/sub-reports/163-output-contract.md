# 163：首行和主机端输出、契约、隐藏接口清单（第十轮）

## 1. 一句话结论

**这块没有合入前必须处理的代码问题。** 第 5、6、7、8 条和维甲-1、8、9、10、11、12 都做了，主机端行为我实际跑过：只改了该改的地方，退出码和"结果未知／未发出"的分类没变。最要紧的两点：

- docs 仓 `testing/cases.md:34` 的合入前真机清单还写着"任务四分类及用户选择 return/discard"。第 13 条已经删了这套做法，用户照这张清单做真机会去测不存在的行为（163-1，合入前建议，改一句话）。
- `scroll-until` 首行确实变短了，但每次找到之后紧跟的三行 `Requested:/Resolved:/Selected:` 仍然原样回显方向和容器，九取-3 想去掉的内容挪到了第 2 到 4 行。这是基线就有的，不是这一批引入的（163-2，合入后）。

## 2. 核了什么、怎么核的

- 读了 `89c9675..69ce112` 里 `ui_output.py`、`ui_client.py`、`protocol.py`、`app.py`、`coordinator.py`、`job_commands.py`、`pointer_plan.py`、`activity_intents.py` 的改动，以及 `HiddenApi.kt`、`UiBudget.kt`、`UiPolling.kt`、`WireContractTest.kt`、`test_wire_contract.py`、`AGENTS.md`、`android/Taskfile.yml`、`contract/README.md`、指引和 docs 的相关段。
- 新旧对照：把 `89c9675` 的主机端源码解成单独的包，用**同一份当前契约**里的 103 份回执样本分别跑新旧 `result_line`，逐条比较首行（脚本在 `$S/agents20/tmp-163/diffout.py`）。
- 首行统计：从这一轮 16 次正式运行（342 条文字首行）和上一轮 `r8-*`（22 个目录，690 条）的 `child.stdout` 取第一行。保存路径长短取决于环境，所以另算了一份把 `snapshotPath`、`imagePath` 的值替换成 `P` 之后的长度（脚本 `firstlines.py`、`stats2.py`）。
- `change` 同源检查：用当前的 `change_state` 重算所有带 `data` 的真实 JSON 回执（正式运行加 `runtime/*/commands`），再和回执里的 `data.change` 比较。
- 跑了 9 个主机端测试文件：689 passed、1 skipped（在 `$S/r10/run` 下运行；先确认过这个副本和 `prod` 的 `androidctl/`、契约文件逐字节相同）。
- 设备端只读了源码和 JVM 测试，没有运行。

## 3. 发现

### 确定缺陷

**163-1　合入前的真机清单还写着已删除的后台屏任务保护（合入前建议）**
- 位置：docs `testing/cases.md:34`："会话核……idle 到期、任务四分类及用户选择 return/discard"。
- 后果：第 13 条之后，任务只分两组，关闭时默认归还，`--return-tasks` 已删（当前 `SKILL.md:28-30`，docs `reference/ui.md` 的表格）。决定第七节第 4 条规定用户在合入前按这张清单做真机，所以一定会读到这一句。它会让用户去测拒绝关闭和二选一，而这两样已经不存在。
- docs 仓里其余提到 `--any-of`、`--idle`、`--extra`、借用粘贴、`observedControl` 的地方我都搜过，只有这一处没跟上（`development.md:66` 是迁移表，写的是"已删除"，没错）。
- 解决标准：改成"默认归还 moved/foreign、`--discard-tasks` 直接销毁、归还失败保留会话"。

**163-2　`scroll-until` 找到之后，第 2 到 4 行仍然回显方向和容器（合入后）**
- 位置：`ui_output.py:713-765`（`selection_lines`）。`scroll-until` 请求里的动作是 `scroll-until`，实际选中的动作是 `scroll-down` 之类。`mapped_scroll_route`（`:768-785`）只认识 `scroll-*` 到 `page-*` 的对应，于是每次都判成"选择变了"，多打三行 `Requested: {...direction...}`、`Resolved: {...}`、`Selected: {...}`。
- 实证：这一轮 9 次 `scroll-until` 找到，9 次都有这三行，例如 `r9-fixed-s1-01/evidence/cli/...cb5434a/child.stdout` 第 2 到 4 行；上一轮是 25 次里 24 次。契约样本 `scroll-until-last-step-found` 用当前代码渲染，结果也一样。
- 后果：九取-3 要"去掉方向、容器"，首行做到了（中位从 269 降到 116 字符，路径不计），但同样的内容每次换个位置又出现约 280 字符。另外，这三行原本表示"工具选了和你请求不同的目标或动作"，这里每次都出现，会让这个信号失去意义。
- 范围：基线就有，第九节第 8 条把这一批限定在首行，所以不算没做到。建议合入后让 `scroll-until` 选中的方向动作不计作"选择改变"，并补一条断言。

**163-3　`run snapshot.;` 这类标点在另外两处仍会出现（合入后）**
- 第 7 条点名的那一处已改（`ui_output.py:206`）。但 `unknown_facts` 的三句固定提示都以句号结尾（`:452-463`），后面如果接上 `Output.context` 的设备或会话来源（`output.py:47-67`，仅在 `--device`/`-s` 不是从参数来时出现），又会变成 `.;`。
- 我实际跑出来的样子：`click: UNKNOWN; Reply lost; ...; Do not repeat automatically; first check the effect with read-only observations.; device=abc(default) session="task"(env)`。
- 只读命令结果未知时，`run snapshot` 还会说两遍：`Observation: unavailable; run snapshot; Read-only reply unavailable; query again. For a new sample, run snapshot.`
- 正式运行都用参数传设备和会话，一次也没碰到。概率低，只影响观感，合入后顺手改即可。

### 设计取舍

**163-4　`open --move-existing` 报完成时，首行仍带完整的 `taskMovement` 对象**
- 这一轮最长的首行就是它：`r9-longpage-01` 的 `open com.chrome.beta --move-existing --screenshot`，1,337 字符（路径不计 993），其中约 800 字符是搬动任务的完整活动信息。
- 这是 `COMMAND_FIELDS["open"]` 完成那一列有意保留的（`ui_output.py:64-65`，旧代码的 `SUCCESS_FIELDS` 也有），不在这一批首行清理的范围里。
- 代价：保留，调用者在首行就能看到搬了什么；精简（例如只留 taskId 和包名），可以省约 700 字符。我倾向合入后精简，完整对象留在 `--json` 里。

**163-5　`change` 只在主机端写入，契约样本里没有它**
- 实施方选了一个可选的字符串，只在 `UiClient.request` 末尾写一次（`ui_client.py:181-182`）。拼首行时先读这个字段，没有才用同一个 `change_state` 现算（`ui_output.py:520`）。所以首行和 `--json` 用的是同一个函数，这一点我确认过。
- 代价：契约样本是设备端的原始回执，一份都不带 `change`（我数过，0 份）。"公开命令的 JSON 里确实写了"这件事，只靠 `test_ui_execution.py:319`、`:873`、`test_ui_delivery.py:395`、`test_observation_files.py:1775` 这几条测试守着。好处是设备端和契约不用跟着改。我认为可以接受。

### 证据不足

**163-6　`open --url` 打印处理者包名，没有一次真实设备上的文字记录**
- 16 次正式运行里没有一次用 `open --url`。针对性验证里唯一一次是 `r9-s05-035`，带了 `--package`，而且跑在第六段之前的主机端上。
- 已能确认的部分：设备端真实回执里有 `handler.component`，形如 `com.chrome.beta/com.google.android.apps.chrome.IntentDispatcher`（035 的 stdout）。我把这份真实 JSON 交给当前的 `result_line`：去掉包名得到 `open: done; change=changed at windows,content; handler="com.chrome.beta"; display=0`；带上包名就不打印。主机端测试 `test_result_output.py:86-127` 覆盖了带包名、超长网址或包名、`--action`、`--data`、未完成这几种情形。
- 还缺：没带 `--package`、交给系统选处理者的一次真机文字回执。最小验证：在模拟器上跑一次 `open --url https://example.org/`。打印出处理者包名，说明行为成立；不打印或打印成整个对象，就是缺陷。

**163-7　跨平台导出命令在 Linux 和 macOS 上没有真跑过导出**
- `AGENTS.md:57-63` 写"在 Windows、Linux 或 macOS 上运行 `task android:contract:export`"。实施方只在 Windows 上真导出过（`r9-checks/s07-contract-export-01.log`）。Linux 只验证了任务的调用参数（`s02-task-linux-probe-02.log`，没有 JDK），macOS 没有任何记录。实施方自己的材料如实写了这一点。
- 任务写法和现有的 `gradlew` 任务一致（`android/Taskfile.yml:4-12`、`:21-31`），大概率能用。真机检查时在 Linux 上跑一次即可。

### 可选建议

- 163-8　`observations.md:131-143` 说了 `data.change` 和首行同源，但没有列出这个词可能的取值（`changed`、`unchanged`、`unknown`、`unsettled`、`loading`），只有 `unsettled`/`loading` 经"page may still be transitioning"间接讲到。真实记录里只见过 `changed`、`unsettled`、`loading`。按"指引只改已有句子"的约定，可以不加。
- 163-9　`contract/README.md` 没跟上这一批新加的契约内容：`vocabulary.keys/modifiers`、`nodeEncoding.parameterizedActions/ordinaryViewActions`、`limits.MAX_POINTERS/MAX_GESTURE_MS`，以及 `nodeTargets` 里那份带 `hostTarget` 的样本为什么两端结论不同。
- 163-10　`fill` 结果未知时，`fill=not sent, reason="Fill has not been dispatched", sent=false` 仍是三个字段说一件事（`r9-web-weather-01` 那条）。九取-6 只点名了提交那一步，这里没做不算漏做。如果再清首行，可以按同样的规则合并。
- 163-11　`wait --screen-change` 的回执里有 `data.predicate.change`（一个对象），新加的 `data.change` 是一个词，两者名字相同、含义不同。目前 `wait` 不会生成 `data.change`，暂时不冲突；以后要是让 `wait` 也写 `change`，注意区分。

## 4. 实施方说法与事实不一致的地方

没有实质性的不一致。两处说得略满或需要补一句：
- `AGENTS.md:57` 写"Windows, Linux or macOS"都能导出，实际只在 Windows 上真跑过（见 163-7）。实施方在 `r9-second-implementation.md` 里写明了"不宣称 Linux 已实际导出"，所以是文件里的措辞比证据宽，不是交回材料有误。
- `r9-seventh-implementation.md` 说新的屏外样本是"经真实 UiSemantics.project / NodeEncoding.node 生成"。设备端那一半确实是生成的，但主机端应得的 `hostTarget=true` 是 Kotlin 测试里手写的常量（`WireContractTest.kt:222-225`），用来钉住现状，不是由生产代码算出来的。实施方另一句"保 hostTarget=true 的现状"说法准确。

## 5. 核过没问题的

**第 5 条，`open --url` 处理者**
- 只在 `open`、报完成、请求里有 `url` 或 `urlSummary`、没有 `package` 或 `packageSummary`、并且有 `handler.component` 时，才打印 `/` 前面的包名（`ui_output.py:320-329`）。
- 5 份只用 `--action` 的完成样本不打印；契约断言 `test_wire_contract.py:1318` 仍成立。

**第 6 条，首行再清一次（新旧对照：103 份样本里 15 份首行变了，全部在预期之内）**
- 九取-3：`scroll-until` 找到时，首行从 `match={"matches":1,"refs":[...],"complete":true,"unknown":0,"scope":"last original container subtree"}; completedSteps=2; stop=found; direction="down"; container={...}` 变成 `match={"complete":true,"unknown":0}; completedSteps=3`。没找到时仍打 `stop=` 和匹配引用（`ui_output.py:180-195`，测试 `test_wire_contract.py:1128-1160`）。
- 九取-4：`open-permission-error-recovered` 首行从 115 字符变成 21 字符，`permissionPromptError` 只留在 JSON 里；结果未知时仍打印。
- 九取-6：同一句原因不再打两遍，结果未知时去掉"local target verification=… takes precedence…"那句解释，"提交没有发出"只写 `submit=not sent`。去重比的是原始原因文字，原因不同就保留（`ui_output.py:159`、`:636-661`、`:664-685`）。`range-unobservable` 从 520 字符降到 449，`fill-focused-input` 从 408 降到 355。
- 真实例子，这一轮：`check: UNKNOWN; Current window root is unavailable; change=unsettled at windows,selection (page may still be transitioning; change comparison is incomplete); dispatchStarted=true; verification="unobservable"; …; Do not repeat automatically; first check the effect with read-only observations.`
- 同类真实例子，上一轮：同一句原因在 `verificationError=` 里再出现一次，还多了约 75 字符的 precedence 解释。
- 结果未知的首行（路径不计）从中位 648 字符降到 420，`next=ime`、`submitTarget=` 都保留。`fill` 那条（`r9-web-weather-01`）每一步写明了 `sent=true` 还是 `sent=false`，最后有"不要自动重复，先只读核对"，调用者需要的信息没有丢。

**第 7 条**：`ui_output.py:206` 去掉了句号。这一轮 3 条带 `run snapshot` 的首行都没有 `.;`。

**第 8 条，`change`**
- 优先级从拼首行的函数挪进 `change_state`（`ui_output.py:479-507`）。我逐条比较了旧代码里注释文字的判断条件，新旧等价。
- 76 份第六段之后的真实 JSON 回执，`data.change` 全部等于重算值。另有 43 份不一致，都是第三、五段时的旧主机端生成的，那时还没有这个字段，属于预期。
- 首行 `change=` 在两轮真实记录里的取值都只有 `changed`、`unsettled`、`loading` 三个。

**维甲-9**
- 完成和其他情形改成两列表（`ui_output.py:38-94`）；`open` 那张表只对 `open` 生效（`:311-313`）；错误字段改用 `Output.error_fields`（`:249`）；`errorMessage` 的两种转义没有合并。
- 除上面列出的预期变化外，新旧首行逐字相同。`type` 的 `textLength=` 和 `requestedIntent` 少了 `extraCount`，属于第一段删 `--via`、`--extra` 的连带变化，不归这一段。

**维甲-10**
- 5 处都改成 `request_failure`（`protocol.py:168-178`）：`TransportFailure` 报结果未知，其他错误报未发出，语义和旧代码逐支一致。
- `Device.call` 把连接耗时传进去，值为 0 也保留，没有计时就不加这个字段（`coordinator.py:189-197`），新测试覆盖 3×2 种组合（`test_connection_lifecycle.py:28-65`）。
- 晚回包、排队未发出的既有测试都通过。"节点类等待成功"三处合成 `is_node_wait_success`（`ui_client.py:689-694`）；`pointer_plan.COMMANDS` 已删。

**维甲-11**
- 按键名、修饰键、两张动作编号表、两个手势上限，由 Kotlin 从生产代码直接导出（`WireContractTest.kt:99-104`、`:255-256`、`:404-409`），和审过的契约整节比较（`:151-205`）；Python 再和自己的表比较（`test_wire_contract.py:490-540`）。
- 屏外样本 `offscreen-show-on-screen` 钉住了"设备端不算目标、主机端保留引用并只给 `reveal`"的现状（`test_wire_contract.py:562-592`）。

**契约整体**
- 现在 9 份等待样本、65 份动作、6 份复合、12 份采集、7 份节点目标，其余各节不变。
- 删掉的是 `pasteResults` 整节（9 份）、7 份 `any-of`/`idle`、`check-observed-control`、`session-close-blocked`；新增 `fill-relocated-submit` 和屏外样本。1,556 行的改动量主要来自第一段删除。

**维甲-8**
- `HiddenApi.kt:19-124` 的清单和我在源码里搜到的全部反射点一一对应：`HiddenApi` 自己的成员，以及 `ActivityTasks`、`WorkDisplay`、`ActivityLaunch`、`AccessibilityConnection`、`NotificationOperations`、`ClipboardAccess`、`DisplayTasks` 里的直接反射，使用方文件名也对得上。
- 注释开头写明"只是核对过的声明，不保证设备、权限或厂商系统"，没有写超出依据的保证。
- 同一成员两种写法合成 `parceledListContents`，原来按运行时类取方法，现在按 `ParceledListSlice` 取，对同一个对象调用的结果相同。

**维甲-1、12**
- 观察期限公式收成 `observationDeadline`（`UiBudget.kt:5-9`），6 处调用，界面相关路径里没有剩下直接读系统时钟的地方（其余直接读的是网关、会话、事件、截图有效期，实施方明确排除了这些）。
- 测试通过构造时注入时钟真正控制时间（`UiBudgetTest.kt`、`UiPollingTest.kt:9-63`、`UiActionsTest.kt:80-89`）。
- detekt 阈值调好后，压告警的注解从 23 处降到 3 处；4 个夹具文件已拆出；测试辅助函数加了默认参数。

**尾修 `69ce112` 的预算测试是改对了，不是放松了**
- 原断言要求两次请求的整数 `timeoutMs` 单调不增。这个数要经过本地相对预算、接收端重建截止时刻、发送前取整，Windows 的时钟精度又是 15.6 毫秒，所以会出现 4869 对 4868 这种假失败（`r9-checks/s07-host-quality-02.log:219`，我看过原件）。
- 新断言直接记录每次 `LocalCall.call` 收到的绝对截止时刻，要求全部相等，并保留"大于 0、不超过 5000"的上界。如果刷新时重新算 `now + timeout`，在 Linux 上一定失败。
- 只有一点弱化：在 Windows 的粗时钟下，如果两次计算落在同一个时钟刻度里，可能测不出这种回归。好在 Linux 也跑这条测试，可以接受。

**`AGENTS.md` 和 `android/Taskfile.yml`**
- `AGENTS.md` 这一批改了两处：原因码"下一步"一列的那句；导出命令改成 `task android:contract:export`，说明了候选文件位置和"有意失败"的提示。两处都和任务定义一致，校验步骤也保留了。

**第 3 条**
- `SKILL.md:57` 补的那半句有原始记录支持：`r9-s05-035` 报完成，同一次附带的界面已经是 Example Domain，地址栏是 `example.org/#r9-guidance`；`038` 的标签页清单显示是新开了一个标签页，自有的那个新标签页和同网址的页面都没被复用；正文补读 0 次。

## 6. 没核到的

- `HiddenApi.kt` 里每个成员后面标的 AOSP 和 SDK 版本，以及"公开 SDK 还是隐藏接口"的分类：这里没有 AOSP 源码和 android.jar，无法核对。
- 设备端测试（`WireContractTest`、`UiBudgetTest`、`UiPollingTest`）没有运行，只读了源码，看了实施方的日志汇总（`s07-contract-producer-01-tests.json` 3/0、`s07-android-tests.json`）。
- `fill` 补发提交、动作后观察、默认归还这几段的行为本身，属于其他专题，这里只核了它们在首行和 JSON 上的呈现。
- 正式运行里调用者有没有真正读 `data.change`：10 条 `--json` 命令我没有逐条追到模型的后续动作。
