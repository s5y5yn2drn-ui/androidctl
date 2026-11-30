# 165：裁决落实核对（逐条）和过程约定

候选：产品 `69ce112`（分支 `r10`），docs `fa2f130`；基线 `89c9675` / `df1b149`。
清单：`/home/user/androidctl/review/androidctl-r9-decisions.md`（下称"决定"）。
行号都以 `69ce112` 为准，我自己打开核对过。设备端前缀 `android/app/src/main/java/com/rainng/androidctl/`，主机端前缀 `androidctl/src/androidctl/`。
下文说的"实施方材料"指 `$S/r10/ev/ultragoal/2026-11-11-next-improve/` 下的文件（`$S` 是公共说明里的 scratchpad）。

## 1. 一句话结论

**合入前没有必须处理的问题。** 清单上的 29 条可见改动和内部整理，加上指引三句，源码里都能找到对应的改动；8 个提交和测试时冻结的目录树逐文件一致；16 次正式运行都在最终版本上跑。

有两点建议在合入前补上，都是交回材料和测试层面的事，不用改产品行为：

- **交回材料缺三样东西**：失败分类、单独的偏离清单、"清单之外处理了哪些问题"的清单（165-1、165-2）。失败分类是用户明确要的，实施方没有做，结果页逐条写了"不归因"。
- **第二节第 1 条要求"两个调用点各补一条测试"，没有做**，也没有列为偏离（165-3）。

## 2. 核了什么、怎么核的

- 逐条对照决定第二节 16 条、第三节 13 条、第四节、第一节第 6 条。每条都打开当前源码或 `git show <提交>` 看了改动，没有只读实施方的说明。
- 拿 `r9-checks/sNN-vNN-source.json` 里每个文件的哈希，和 `git show <提交>:<文件>` 逐个比，脚本在 `$S/agents20/tmp-165/cmp.py`。8 个提交全部一致：除了换行（CRLF）不同，没有一个文件不同，删掉的文件也对得上。
- 把默认归还验证用的 S05 快照还原成目录树来比：`e45ef1a` 打上 `r9-checks/s05-v01-source.diff`，它的设备端目录和 `539d883` 完全相同。
- 看了各段测试日志的末行（通过数、首次失败）、各个复用说明（`*-reuse.json`）、`git diff c397d9a..69ce112 --stat`，还有 `git diff 3382121..69ce112` 和 `git diff 539d883..69ce112` 里与 fill、默认归还相关的文件。
- 16 次正式运行：看了每题的 `prompt.md`（全部指向 `r9-final-materials-v2`，产品写的是 `69ce112`）、`registration.json`、`r9-final-materials-v2/summary.json`。指引文件的哈希和 `69ce112` 的文件对得上，只有 `SKILL.md` 因换行不同，实施方已经说明。
- 读了 `AUTHORITY.md`、`VERSIONS.md`、交付页、结果页、计划页、各段实施记录、F1 和 F2 各两份独立核查、两份审题报告，以及运行记录里讲 S05 的那一节。

## 3. 发现

### 确定缺陷（都是合规层面，不是产品行为错误）

**165-1 没有失败分类（合入前建议）**

- 决定在哪里要求：第六节第 3 条（"失败按工具、指引、App、站点、题面、模型分类"）、第七节第 1 条（"逐题结果表，带失败分类"）。
- 实际情况：
  - 结果页 `stages/42-r4-decisions/r9-results.md:5-23` 的表只有"业务判定"和成本几列，没有分类这一列。
  - 正文对每次失败都只写"不归因"。例如 Feeder 保存重开写了"未证明无合法取链路径或工具障碍"；Maps C1 写了"根因未知"；README 写"当前没有足够证据把这些单次失败统一归因于产品或环境"。
- 实施方自己的计划里写着要分类：`efficiency/r9-question-set.md` 写了"实际失败按工具、指引、App、站点、题面、模型分类"，`r9-lifecycle-design.md:189` 也写了"逐题失败分类"是必交项。
- 后果：用户拿不到"哪类问题该谁修"的结论。决定在原来五类之外加"模型"一类，就是为了让"模型自己违反题面"这种情况有地方放。Feeder 那次的外跳，题面明确禁止，模型的答复里也承认了，本可以记为"模型（是否兼有题面问题待查）"。
- 解决标准：给 16 题（包括非零退出码较多的天气、铁路）补一列，用六类里的一类或"未定"，每格附一句依据。依据不足时写"未定，缺什么证据"，但不能整列空着。

**165-2 没有单独的偏离清单和清单外处理清单（合入前建议）**

- 决定在哪里要求：第七节第 1 条要这两份清单；第一节第 3 条要"偏离单独提交、列成清单由用户追认"。
- 实际情况：
  - 交付页 `deliverables/r9-candidate.md` 只有"能力代价与重要代理判断"一节，讲 F1 和 F2。
  - 计划页 `r9-plan.md` 末尾有一小段"重要代理偏离、清单外问题"，但也只讲 F1。`AUTHORITY.md` 写的是"没有新增偏离行为提交"。
  - 实施方自己的 `r9-lifecycle-design.md:189` 写过"r9-plan 的简表不能代替这些最终交付"。
- 我核到的、应该进这两份清单的事：
  - 165-3 那条测试没补；
  - 165-4 那半句指引缺真实记录；
  - 维甲-12 的 Linux 导出没有用真 Gradle 跑过（165-7）；
  - 选择（`select`）命令新增了预算检查：`FocusedInput.kt:94`、`:99` 两处 `budget.check()`，被 `UiSelection.kt` 两处调用。预算用完时，`select` 会在查焦点之前报超时。这是行为链里的一处小改动，只写在 `r9-third-implementation.md` 的"收口差量"里；
  - F2 这件清单外的事最后定为"不改"。
- 解决标准：两张表各一页，每行写改前、改后、依据、提交。

**165-3 第二节第 1 条的"两个调用点各补一条测试"没有做，也没有报为偏离（合入前建议）**

- 已经做的部分：
  - 产品改动做对了：共用的轮询函数 `UiPolling.kt:3-16` 第一次读用整条命令的期限。focus 之后的调用点 `FillSequence.kt:153`、submit 之前的调用点 `FillSequence.kt:223` 都改成用它，期限来自 `FillSequence.kt:326-328`。
  - 测试只有共用函数本身的单元测试：`UiPollingTest.kt:9`、`:21`，读平台用的是一个假函数。
- 没做的部分：原来那条测试（决定第十节第 2 条点名，`89c9675` 里的 `UiActionsTest` 第 16 行起）被整条删掉，换成了别的内容（`UiActionsTest.kt:16` 测的是"已有观察时收尾"）。两个调用点都没有自己的测试：测试目录里搜不到 `awaitInputFocus` 或 `inputFocusDeadline`。
- 实施方知情：`r9-third-implementation.md` "实施交接时的运行缺口"一节写了"不等于两条完整假平台 fill 链"。但交付页和偏离清单里没有提这件事。
- 后果：以后有人把某个调用点改回用本地期限，现有测试拦不住。
- 解决标准：给 focus 后、submit 前各补一条测试。在本地观察窗口已过、请求期限还有余量时，断言会读一次平台，并且读到就绪后会继续往下走。

**165-4 新写的"写回原内容"那半句没有真实记录（合入前建议，或在交回材料里注明）**

- 决定在哪里要求：第四节第 3 条、第六节第 5 条要求组合做法"读剪贴板、写剪贴板、对目标发粘贴动作、写回剪贴板"先走通，再写进指引。
- 实际走的路径：主屏、后台屏各一次，原剪贴板都是空的，最后用 `clipboard clear` 恢复（`r9-runtime-preparation.md:196-201`）。
- 指引写的是：`input.md:10` "use `clipboard set` to write the original text back or `clipboard clear` if it was empty"。前半句"用 `clipboard set` 写回原文"没有被走过。
- 实施方在交付页如实写了"未证明非空……能自动恢复"，但没有把它当成缺了一条真实记录的新句子来处理。
- 解决标准：二选一。在主屏补走一次"原剪贴板是非空纯文本 → set → paste → set 写回 → get 核对一致"；或者把这半句列进偏离或追认清单。

### 设计取舍

**165-5 F1：按决定做的，但和问-丙的原话有差距，应该交用户追认**

- 决定第十节第 1 条写的是："动作之前不存在或值不同"用 `fill` 开始时留下的那份界面来比。`157-source-check.md:62` 点名就是 `FillSequence.before`。
- 当前代码：
  - `FillSequence.kt:49` `before = ui.snapshots.cached()`；
  - `FocusedInput.kt:59-79` 拿新输入框和这份 `before` 比（同一地址已采到且值不同，或者完整窗口里确实没有这个框）；
  - `FocusedInput.kt:29-40` 再加上"值不能为空""不是密码框""能接受输入法动作"这几条；
  - `FillSequence.kt:70-73` 只在带了 `--submit`、原输入框读不到值时才进入补发。
- 所以 F1 是"按裁决做的"，不是偏离。实施方定案时也走了规定的过程：两份独立核查在 `r9-fill-decision-sol.md`、`r9-fill-decision-astra.md`，两份都推荐 A，都点出了时间差的风险。主 agent 的定案和回应反证写在 `AUTHORITY.md` 的 R9-F1。
- 代价：问-丙用户的原话是"新的输入框在动作之前不存在，或者存在但值不同"。实施方在真实 Chrome 上做出了反例：新框在那份旧界面之后、写入之前就已经出现并且值相同，工具照样把提交补发了过去（`AUTHORITY.md`、`r9-third-implementation.md` 页首）。也就是说，用户说的这条安全条件，实际上是"和命令开始时手里那份界面比"，不是"和动作那一刻比"。
- 我的倾向：保留 A。但应该把它作为"用户安全条件的实际含义"放进追认清单，让用户明确接受。现在它只写在交付页的"能力代价"里，措辞太绕，用户不一定读得出来。

**165-6 F2：是"清单外的问题，定为不改"，过程基本合规**

- 不是偏离：天气题里 focus 之后身份比较拒绝了 fill，实施方查后决定不改代码。
- 两份独立核查都在：`r9-focus-name-sol-review.md`、`r9-focus-name-astra-review.md`。
- 一处不足：Sol 那份自己写着"具体模型名称以主 agent 的 spawn 记录为准……无法独立核实"。授权要求的"两个独立模型"，有一个从记录上无法确认是哪个模型。F1 两份核查和两份审题文件里，也只有"Sol""Astra"这两个称呼，没写模型标识。
- 建议：在偏离或清单外清单里给 F2 记一行，写上两份核查的模型身份。

**165-7 尾修 `69ce112` 的性质：补前面漏掉的东西，混了两件不相干的事**

- `git diff c397d9a..69ce112 --stat` 只有两个文件：`skills/androidctl/actions.md`（删一句）、`androidctl/tests/test_ui_reading_delivery.py`。设备端和契约一个文件都没动，复用设备端测试结果是合理的。
- 删的那句是 "It never chooses another field/button"。从第三段 `3382121` 加上补发起，这句就和行为矛盾，一直留到 `c397d9a`。是累计源码评审发现的，属于第三段漏改。
- 测试的改动：把"第二次请求的 timeoutMs 不大于第一次"换成"所有调用的绝对截止相同"。起因是 Windows 上首次失败多了 1 毫秒（`r9-checks/s07-host-quality-02.log`），Linux 上通过了。
- 两件事放在一个提交里，提交信息 `fix(ui): align fill guidance and refresh budget checks` 也写了两件。实施方把尾修算进第一轮，没有单独成一轮，决定第七节第 1 条允许"各算新的一轮"。这里没有对错，只是不在七段的计划里，交回材料应该写明。

### 证据不足

**165-8 第六节第 6 条"降级多出几次补读"实际上没测出来**

- 长网页那次两棵树都不完整（partial）。新规则要求两份界面可比（`UiPostAction.kt:356-362`），所以这条规则根本没有触发。实施方写的"补读 0"说明的是"这次规则没起作用"，不是"规则不增加补读"。
- GitHub 那次的 5 次补读能不能算在规则头上，未知（结果页"GitHub C2"一节）。
- 缺的东西：一次树完整、点同页锚点的真实记录，最好同时记下当次结果分类是不是由这条规则降下来的。
- 正反结果意味着什么：补读多 → 考虑给同页锚点开例外（决定说过，结果不好可以调整，算一处偏离）；补读少 → 维持现状。

**165-9 维甲-12"Windows 和 Linux 都能跑"，Linux 只核到了命令和参数**

- 在 Windows 上真的跑过导出，记录是 `s03-contract-export-0*.log`。
- 在 Linux 上只用一个假的 gradlew 核了命令、参数和环境变量（`r9-checks/s02-task-linux-probe-02.log`，退出码 201 是有意的）。实施方自己写了"不能记实际 Gradle 导出通过"。
- 补法：在有 JDK 和 SDK 的 Linux 上跑一次 `task android:contract:export`，看末尾是不是"候选已导出"那条有意的失败。

### 可选建议

- **165-10** 交付页 e45ef1a 那一行写"贯通观察、缓存、find 重读和 REF 准入"。这个提交其实只改了 `UiPostAction.kt`，另外加了测试；find 先重读、REF 准入是原来就有的代码，这次只是补了测试（`UiSnapshotTest`）。建议改成"降级后，原有的 find 重读和 REF 准入随之生效（已补测试）"，免得读者以为改了好几处。
- **165-11** 可读性，见第 4 节后半。

## 4. 实施方说法与事实不一致的地方

- **自己定的计划和最后的结果对不上**：审题稿和生命周期核对都写了要"按六类分类""交偏离清单和清单外清单"，结果没有交（165-1、165-2）。
- **"没有新增偏离行为提交"（`AUTHORITY.md`）**：从 git 看属实，没有单独的偏离提交。但 165-3、165-4 这种"没按要求做完"的地方也没有列出，读起来像是全部照做了。
- 其余我抽查的说法都和事实一致：
  - 16 次都在最终版本上跑；
  - 每段测试都对应各自冻结的目录树，并且这些树等于提交；
  - 首次失败都保留了：`s01-quality-01`、`s03-quality-01`、`s06-*-01`、`s07-host-quality-02`；
  - 尾修期间设备端文件逐个相同。
- 交付页、结果页"平实的话"做得不够，下面是三个最难懂的句子。
  - `AUTHORITY.md` F1："缺席只按相关完整样本和可判别地址认定，绝不宣传为实时动作前不存在或证明写入因果；partial 中未采到不算缺席，已采到且可信异值仍是正向证据。"
    难在哪：一句话里有五个没定义的概念（完整样本、可判别地址、实时、partial、可信异值），读者得先读懂源码才知道它在说"只和旧的那份界面比"。
  - 交付页："最后 Fresh 撤销资格仍为运行验证缺口。"
    难在哪："Fresh"是内部名词，"撤销资格"指的是哪一步没说。白话应该是："补发前的最后一次重读如果发现新框不合格，会放弃补发；这条路径还没有在设备上碰到过。"
  - 结果页 Maps 拖图："003 drag及006／007滚动原为unsettled，后继实际图支持地图移动及地点页滚动，不改成全程settled。"
    难在哪：编号、英文状态词和否定句叠在一起，意思其实是"这几步回执当时报'可能还在变'，后面的截图证明地图确实动了"。
- 通篇还在用内部代号：root、operator、fresh、Sol/Astra、U44、R9-F1、S03/S05、v02、cached-gap、NTP、Q。决定第七节第 1 条要求"不用内部代号"，这一条没有做到。
- 交回材料也没有按"每轮一页、每段一节写改前改后、对应哪次真实记录"来组织：交付页的表只有"实际变化"和增删行数，其余散在七份实施记录里。

## 5. 核过没问题的

**第二节 16 条**（"做了"都是指源码里看到了，依据就在后面）

| # | 结论 | 依据 |
| --- | --- | --- |
| 1 | 产品做了，测试部分做了（见 165-3） | `UiPolling.kt:3-16`；`FillSequence.kt:153`、`:223`、`:326-328` |
| 2 | 做了 | `FillSequence.kt:70-73`、`:277-310`；`FocusedInput.kt:6-40`、`:59-79`、`:87-111`；首行 `ui_output.py:361`（`submitTarget=`）；契约样本 `fill-relocated-submit`，旧样本 `fill-focused-input` 保留；`actions.md:162` 起 |
| 3 | 做了 | `SKILL.md:57`；四件事的真实记录在 `r9-runtime-preparation.md:205-207`：从 NTP 起步，新开了标签页，回执报完成并带回新页面正文，补读 0 次 |
| 4 | 做了 | `UiPostAction.kt:356-388`（标题被截断或为空时不降级）；`e45ef1a` 加了 4 条测试，其中一条点带链接的节点、标题不变时报"可能还在变" |
| 5 | 做了 | `ui_output.py:322-329`，只在带 `--url`、没有指定包名、结果为完成时打印 |
| 6 | 做了（粗核） | `ui_output.py:37-90`（每个命令"完成／其他"两列字段表，`open` 完成时只有 `taskMovement`，权限框错误只在"其他"那列）；`:182-195`（`scroll-until` 找到目标时只留找没找全、还有几个不确定）；`:664-682`（提交没发出时去掉重复的那句原因） |
| 7 | 做了 | `ui_output.py:206` 是 "run snapshot"，后面没有句号 |
| 8 | 做了 | `ui_client.py:181-182` 在输出之前把 `change` 写进结果数据 |
| 9 | 做了 | 手势从 0 数（`3382121` 里的 `PointerGesture.kt` 改动）；按键里的 `syncReturned` 删了，手势里的保留（`PointerGesture.kt:313`）；契约样本改了 10 份按键、5 份手势 |
| 10 | 做了 | `BorrowedPaste.kt` 和它的测试文件都删了；`--via` 和 `via` 字段两端都清干净（`KeyPlan.kt`、`UiRun.kt`、`SystemActions.kt`）；两个原因码删了；`test_cli_arguments.py:935` 断言 `--via` 会被拒绝 |
| 11 | 做了 | 源码和契约里已经搜不到 `observedControl` |
| 12 | 做了 | 两个参数都删了，`test_cli_arguments.py:936-937` 断言会被拒绝；"两次撞同一个限制就停"只留给 `--gone`（`observations.md`） |
| 13 | 做了 | `DisplayTasks.kt:36-46`（只剩 RETURN、DISCARD 两种模式）、`:69-70`（`rescueTasks`、`disposableTasks` 两组）；`app.py` 只剩 `--discard-tasks`；`externalTasks` 删了；"本会话打开的"登记删了；默认归还的真实记录在 `r9-runtime-preparation.md:209-217`，关闭、替换、接管三个入口都用同一个任务 195 核过 |
| 14 | 做了 | 设备端 `ActivityIntent.kt` 里已经没有 extra、SEND 的代码；`activity_intents.py` 相关部分删了；`--grant-read-uri-permission` 保留 |
| 15 | 做了 | `contract/reason-codes.json` 只剩码和类别两列；`AGENTS.md:49`、`contract/README.md:6` 都改了 |
| 16 | 做了 | `app.py:68` `add_completion=False` |

**第三节 13 条**

| 编号 | 结论 | 依据 |
| --- | --- | --- |
| 维甲-1 | 做了 | `UiBudget.kt:21-25` `observationDeadline`、`:34` 时钟可以注入；`4136edd` 把采集层也换成同一个时钟，涉及 `AccessibilityConnection`、`CollectionNodes`、`TreeCollector`、`UiObservation`、`UiPublication`、`UiRun`、`UiBackend` |
| 维甲-2 | 做了 | `FillSequence.kt` 成了独立文件；`requireCurrentInputFocus` 搬到 `FocusedInput.kt:87` |
| 维甲-3 | 做了 | `UiPolling.kt` |
| 维甲-4 | 做了（粗核） | 7 处收尾都改成调用 `finishAction`：`UiActions.kt:134/180/257/288/376/419`、`FillSequence.kt:116`。三处"派发后核对"的参数没有细核 |
| 维甲-5 | 做了 | `UiPostAction.kt:42-47`（命名条件 `extendCollection`）；`lostFocus` 改成替换表，在 `:443` 起 |
| 维甲-6 | 做了（粗核） | `Sessions.kt` 删了别名 `acquireExistingUi`，加了 `beginAdmission` 和 `finishPreflight` |
| 维甲-7 | 做了 | 永远返回同一值的 `activityLaunchFlags` 已经没有了，参数校验留在 `ActivityIntent.kt:31`；`WorkerConnection` 的回调移到锁外；`DisplayTasks.kt:13-15` 写了线程约定 |
| 维甲-8 | 做了 | `HiddenApi.kt:19-115` 顶部清单；同一成员两种写法合成 `parceledListContents`（`:145`） |
| 维甲-9 | 做了 | 字段表见上面第 6 条 |
| 维甲-10 | 做了 | `protocol.py:168-178` `request_failure`，5 处调用；`coordinator.py:196` 还带着连接耗时 |
| 维甲-11 | 做了（粗核） | 契约里加了按键名、修饰键、两类动作编号三张表，还有样本 `offscreen-show-on-screen` |
| 维甲-12 | 做了，Linux 导出只部分核到（165-9） | `detekt.yml:11-14`；主代码里压这条告警的注解从 22 处减到 2 处；4 个测试夹具搬进了专门的文件；`ui_test_support.py` 加了默认参数；`android/Taskfile.yml` 加了 `contract:export` |
| 维甲-13 | 做了（粗核） | docs `development.md` 删了 58 行，`reference/ui.md` 也压缩了 |

**第四节**

- 三处新句子都在：`input.md:7-11`、`SKILL.md:57`、`SKILL.md:28-30` 和 `displays.md`。
- 删 `--extra` 时只删句子，没有加新的。
- 删掉的能力在指引里也删干净了：`reference.md`、`clipboard.md`、`observations.md`。
- 另外还有为第 1、2、8 条同步写的新段落，属于"改了的行为改对应的句子"，补发那一段有 Chrome 的真实记录。
- docs：九选-2 的两句和第七节的新流程都写了（`development.md` 第 46-50 行一带，`testing/cases.md` 的真机检查小节标题也改了）。

**其他**

- 第一节第 6 条：默认观察时间仍是 1.5 秒（`ui_commands.py:104`、`UiPostAction.kt:225`）。git 里没有 3 秒的改动，导航分类规则也还在。
- 九缺-1 确实没做，`--any-of` 本身已经删了。
- 七段和 8 个提交一一对应，按决定第五节的顺序；尾修是第 8 个。除了尾修，没有看到把不相干的改动混进同一个提交。顺带的改动都能归到某一条：比如第一段的 `README.md` 去掉了 `--via`，第二段的 `FileJob.kt`、`TreeCollector.kt` 是时钟统一和删注解。按决定第五节，相邻段可以挪到一起做：默认归还的指引放在第五段写，没有问题。
- 契约样本在第一、三、五、七段都重新导出了：`s01-wire-export-01`、`s03-contract-export-0*`、`s05-contract-export-01`、`s07-contract-export-01`。

**第六节验证**

- 每个提交前都跑了 Windows、Linux 主机端全测和设备端全测，各段日志都在 `r9-checks/`。
- "复用同冻结版本结果"用了 5 处：s03-v02（只改了一个设备端文件，复用主机端结果）、s05-v02（只改了主机端帮助和指引，复用设备端）、s06（没碰设备端和契约，复用设备端）、s07-v02 和 v03（只改指引和主机端测试，复用设备端）。我按文件哈希核过，每处都确实只改了那几个文件，复用合理。
- 正式运行 16 次：固定四题（V1、S1、C2、C1）、三道网页题（BoE、Met、天气）、铁路、长网页、主题、6 道新题，正好对上；GitHub 就是固定四题里的 C2。全部用 `r9-final-materials-v2`，即产品 `69ce112` 和对应的 APK。
- fill 的针对性验证是在 `3382121` 上做的。之后到最终版本，fill 相关文件只有 `UiPostAction.kt`（第四段同标题降级，补发时传进去的原目标是输入框，没有链接地址，不会触发）和主机端首行（`submitTarget` 那一段没变）改过，所以那次验证仍然作数。
- 默认归还、剪贴板、open URL 的验证是在 S05 快照上做的。这份快照的设备端等于 `539d883`；之后设备端只在第七段改了 `ParceledListSlice.getList` 的取法（行为等价），归还相关的代码没变，所以仍然作数。
- 新题审题：`efficiency/r9-question-review-sol.md`、`-astra.md` 两份。

## 6. 没核到的

- 每段设备端测试压缩包里的逐条测试结果：我只看了日志末行和汇总的 json。
- 维甲-4 三处核对的参数、维甲-6 和维甲-11 是不是完全没改可见行为、维甲-13 压缩后内容对不对、九取-6 首行各个分支的细节：都只粗核了，交给专题助手。
- F1、F2 和审题那几位核查者用的是哪个模型：记录里没有，无法核。
- 正式运行里每条 CLI 的业务细节：我只核了版本身份和题目数量，没有逐题核业务判定。
