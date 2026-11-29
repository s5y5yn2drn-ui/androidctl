# 子评审 150：设备端动作和输入（版本 89c9675）

## 结论

这一块整体可以维护：入口清楚（`UiActions.act/select/key/paste/scrollUntil`），每条路径都按"找到原对象 → 重新读取 → 准入 → 派发 → 核对 → 观察"这一个模式写，原因码基本一致，没有找到能证明的死函数。问题集中在三处：`UiActions.kt` 把整条 fill 流程（220 行）、粘贴目标（80 行）都放成内部类，文件有 1,167 行；"派发后核对加观察"这段收尾在 7 处各写一遍；截止时刻用两种时钟算，又在 5 处各算一遍，JVM 测试因此实际上测不到"稳定窗口"这一层上限。借用粘贴（冻结块）在 70 次运行里一次都没用到，而且现有命令组合起来就能做到。

最值得做的五件事：
1. 【甲】截止统一用请求预算的时钟（9 处 `SystemClock.elapsedRealtime()` 改成 `run.budget.currentTime()`），5 处"稳定窗口截止"收到一个函数里。在已定的 fill 改动（第 1 项）之前做，小。
2. 【甲】把 `FillSequence` 搬出去，和 `FillProgress` 合成一个 fill 文件；`NodePasteTarget` 和 `requireCurrentInputFocus` 也各自搬走。`UiActions.kt` 从 1,167 行降到约 840 行，第 1、2 项改动就只落在一个约 360 行的文件里。小到中。
3. 【甲】7 处"settle + UiEffect.apply + remember"合并成一个辅助函数，3 处"派发 → 待核对 → 核对 → 落结果"合并成另一个，约少 50 行；以后加一种节点动作只需要调用这两个函数。中。
4. 【乙】借用粘贴：建议删掉 `type --via paste`，指引里写明用组合命令代替。可删主代码约 560 行、测试约 600 行。
5. 【乙】`UiEffect` 里的 `observedControl`：建议删掉（约 60 行）。7 次勾选结果未知里只附上过 1 次，而且那一次调用者照样又跑了一次 snapshot。

---

## 一、`UiActions.kt` 的结构

| 部分 | 行 | 行数 | 职责 |
|---|---|---|---|
| `ActionAdmission`、`platformActionResult` | 9-26 | 18 | 准入结果；把平台回执分类为结果 |
| `locate` | 33-58 | 26 | 用选择器定位，不派发 |
| `act`/`withFillFailure`/`actOnTarget` | 60-131 | 50 | 入口分发：`click --touch`→touch，`action`/`reveal`→advertisedAction，其余→performAction |
| `select` | 62-66 | 5 | 交给 `UiSelection` |
| `requireCurrentInputFocus` | 68-95 | 28 | **只有 `UiSelection.kt:41,116` 调用** |
| `scrollUntil` | 97-104 | 8 | 交给 `UiScrollUntil` |
| `advertisedAction` + `awaitReveal` | 133-193 | 61 | 任意已公布动作、reveal 等待可见 |
| `touch` | 195-212 | 18 | 节点中心点触摸注入 |
| `performAction` | 214-258 | 45 | 节点动作总分发（6 个分支） |
| `key`/`keyOnTarget` | 260-266, 382-406 | 33 | 对 REF 的按键或 `type --via keys` |
| `paste` + 内部类 `NodePasteTarget` | 268-380 | 113 | 借用粘贴 |
| `setRange` | 408-451 | 44 | 设置进度值 |
| `withOriginalTarget`/`requireScope`/`requireWindow` | 453-492 | 40 | 作用域守卫 |
| `radioUncheck`/`unchanged`/`sendAction` | 494-566 | 73 | 普通动作派发和核对 |
| `rowCheck`/`checkedNoop` | 568-635 | 68 | 点行来勾选行内控件 |
| 内部类 `FillSequence` | 637-856 | 220 | 聚焦 → 填写 → 核对 → 提交 |
| `ValueCheck`/`awaitValue` | 858-907 | 50 | 派发后的值核对轮询 |
| `invoke`/`invokePlatform` | 909-949 | 41 | 唯一真正调用 AX 动作的地方 |
| `selected`/`selectionReason` | 951-1014 | 64 | 选择器轮询 |
| `readOriginal` | 1016-1045 | 30 | 对原对象做一次新鲜读取（窗口、作用域、身份） |
| `awaitAction`/`awaitInputFocus`/`awaitFocusedFill` | 1047-1112 | 66 | 三个准入轮询 |
| 其余（`captureSuggestedRow`、`requireOperatingWindow`、伴生对象） | 1114-1167 | 54 | |

**`@Suppress` 逐个判断**（本块共 22 个，全项目 83 个）：
- `UiActions.kt:29` `LargeClass`：detekt 把阈值从默认 600 调到了 500（`android/detekt.yml:13-14`），再用注解压住。做完"三-2"以后约 840 行，仍然超过 500，注解还得留着。不建议为了去掉这个注解再拆。
- `UiActions.kt:568/863/909/932/1016` `LongParameterList`（6 到 8 个参数）：都**该这么长**。`invokePlatform` 的 `command` 和 `run.command` 并不总是相同（fill 的聚焦步骤传的是 `"focus"`）；`readOriginal` 的两个布尔开关各有独立的调用方。把参数包成对象没有具体收益。
- `UiActions.kt:163` `LoopWithTooManyJumpStatements`：做了"三-3"之后可以随之消失。
- `UiRefRepair.kt:88/137` `CyclomaticComplexMethod`、`MagicNumber`：注释写的是"保留已评审的权重"。函数本身 40 行，可以读懂；问题在权重有一半没有起过作用（见第七节），不在长度。
- `VisualInput.kt:72/280`、`PointerGesture.kt:92/121`、`KeySequence.kt:47`、`PointerPlan.kt:91`、`AppInput.kt:135/179`、`UiScroll.kt:70`：逐个看过，都是平台边界或固定数组下标，**该留**。
- 范围外，转给对应子评审：`UiPostAction.kt:95` 一个函数同时压了 4 个告警（`settle`），而且第 3 项已定改动就落在它附近。

**一个容易踩的坑**：`withFillFailure` 包了两层（`:60` 一层，`:125` 在 `UiRefRepair.perform` 回调里又一层）。内层不能删。`UiRefRepair.perform` 会用 `run.failure` 把拒绝变成通用结果（`UiRefRepair.kt:27-32`），没有内层的话，fill 的拒绝就不再是三步结构。外层负责选择器路径，以及找回本身抛出的异常。建议在 `:125` 补一行注释说明，不改代码。

## 二、fill 流程现状，以及第 1、2 项落地前值得先做的整理

**流程分布**：`performAction:247` → `FillSequence.perform`（`performSteps:654` → `skipMatchingValue:670` / `focus:723` / `fill:750` / `submit:803`）→ `finish:695`（观察，以及 `UiEffect.apply` 里的 `focusedInput`）。步骤结果存在 `FillProgress`（三个步骤对象，每个对象带 `sent` 标记）。`FillSequence` 自己还有 3 个可变量：`verificationStarted`、`submitIdentity`、`lastInputDispatchAt`。再加上 `UiRun.dispatchStarted`，以及每次等待前必须调用的 `run.remember(result())`。

**一条 fill 里有 7 种截止**：
1. 聚焦准入 `awaitAction`：整条时限。
2. 聚焦后确认输入焦点 `awaitInputFocus(until = inputFocusDeadline())`：聚焦派发时刻加稳定窗口。第 1 项改的就是这里。
3. 填写准入 `awaitFocusedFill`：整条时限。
4. 值核对 `awaitValue`：第一次读用整条时限，之后用 `started + settle`。
5. 提交前确认焦点 `:813`：填写派发时刻加稳定窗口。值核对已经用掉这个窗口时，这里一次也不读，直接报 `notReady`（第 1 项列出的 `:803-813` 就是这个）。
6. 提交 `submitEnter`、IME：整条时限。
7. 收尾观察 `finish:702`：`verificationStarted`，如果提交已发出就用当前时刻。

### 甲-1 截止统一用预算时钟（先做）
- 位置：`UiActions.kt:153, 284, 306, 328, 431, 543, 600, 702, 784`。
- 现状：同一条 fill 流程里，`lastInputDispatchAt` 用 `run.budget.currentTime()`（`:736, :772`），`verificationStarted` 却用 `SystemClock.elapsedRealtime()`（`:784`）。正式运行时两者相同：三处构造 `UiBudget` 都用默认的 `SystemClock::elapsedRealtime`（`UiBackend.kt:115,160`、`TargetManagement.kt:20`）。JVM 测试里则不同：测试版 `SystemClock` 返回 `System.nanoTime()/1e6`（`android/app/src/test/java/android/os/SystemClock.java`），预算时钟注入的却是 0 到 5000 这样的小数（例如 `UiActionsTest.kt:17-19`）。结果是用 `SystemClock` 算出的"派发时刻 + 稳定窗口"总是大于整条时限，`minOf` 总是取整条时限。**fill、range、reveal 和粘贴在核对时受的稳定窗口上限，在现有 JVM 测试里实际上没有被测到。** 第 1 项要改的正是这一层时限，不统一时钟，新补的测试也测不出想要的效果。
- 建议：这 9 处都改成 `run.budget.currentTime()`。
- 收益：去掉一类"测试通过、实机不同"的隐患；第 1 项可以用假时钟写确定性测试。
- 风险：有些测试可能一直依赖"窗口被抹平"，改后会暴露出来，要逐个判断。正式运行的行为不变。
- 工作量：小。验证：跑 Android JVM 测试（`:app:testDebugUnitTest`），不需要设备。
- 附带：`UiPostAction.settle` 的默认 `start = SystemClock.elapsedRealtime()`（`UiPostAction.kt:99`）有同样的问题，交给 UiPostAction 那一块的子评审。

### 甲-2 "派发时刻 + 稳定窗口"收到一个函数
- 位置：`UiActions.kt:170, 335, 432, 786, 854`。
- 现状：同一个公式写了 5 遍，其中 3 处带 `coerceAtLeast(0)`，2 处不带。主机端已经把 `--settle` 限制在 0 到 60 秒（`ui_commands.py:180-189`），所以带不带并没有区别，只会让读代码的人疑惑。
- 建议：在 `UiRun` 上加 `fun settleCutoff(from: Long) = minOf(budget.deadline, from + args.getLong("settleMs").coerceAtLeast(0))`，5 处都改调它。
- 收益：第 1 项（以及以后对"稳定窗口"规则的任何修改）只改一处。行为不变，因为输入已经受主机端校验。工作量小，验证同甲-1。

### 甲-3（可选，和第 1 项一起做）"第一次读用整条时限"抽成一个轮询函数
- 现状：`awaitValue:872-906` 和 `awaitReveal:170-193` 都用一个 `first` 标记实现"第一次读用整条时限，之后受截止约束"，写法几乎一样。第 1 项会在 `awaitInputFocus` 里写出第三份。另外三个准入轮询（`awaitAction`、`awaitInputFocus`、`awaitFocusedFill`）的骨架也一样：`beginCheck → readOriginal → 条件 → awaitNextCheck → 超时报 notReady`。`awaitFocusedFill` 其实就是 `awaitInputFocus` 外加一个 `FILL.notReadyReason` 条件。
- 建议：写一个私有的 `pollOriginal(run, windowId, until, firstReadUntil) { readUntil -> 结果或 null }`，只管循环、`beginCheck`、`awaitNextCheck` 和首读规则，异常处理留给调用方（三处的异常语义各不相同）。`awaitFocusedFill` 改成 `awaitInputFocus` 加一个额外条件参数。
- 收益：约少 25 行，首读规则只有一份定义；第 1 项就变成"`awaitInputFocus` 改走 `pollOriginal`"。
- 风险：`UiActionsTest.kt:16-29` 断言的正是第 1 项要推翻的行为（截止已过时一次都不读、直接报 `notReady`），落地时必须同时改这个测试。工作量小到中，验证用 JVM 测试。

### 甲-4 把 `FillSequence` 和 `NodePasteTarget` 移出 `UiActions`
- 现状：`UiSelection` 和 `UiScrollUntil` 已经是独立的类，构造时接收 `(ui, actions, run, node, original)`。`FillSequence`（220 行）和 `NodePasteTarget`（80 行）却是 `inner class`。它们用到的 `awaitAction`、`awaitInputFocus`、`awaitFocusedFill`、`awaitValue`、`invoke`、`invokePlatform`、`readOriginal` 已经都是 `internal`。
- 建议：新建 `UiFill.kt`，放 `FillSequence` 和 `FillProgress`（共约 360 行）；`NodePasteTarget` 放到 `BorrowedPaste.kt` 旁边（如果乙-1 选删，就直接删掉）；`requireCurrentInputFocus` 移到 `UiSelection.kt`。纯搬移，不改逻辑。
- 收益：`UiActions.kt` 约 1,167 行降到约 840 行；第 1、2 项改动和它们的评审只看一个文件；以后改 fill 不必打开最大的那个文件。
- 风险：只是搬代码。单独提交一次，排在第 1、2 项之前，免得和实施方的改动冲突。工作量小到中，验证用编译加 JVM 测试。

### 第 2 项（新标签页自动补提交）落地时的提醒
现在 `focusedInput` 是在 `finish` 之后、由 `UiEffect.apply` 根据最终观察结果算出来的（`UiEffect.kt:241-284`）。自动补提交必须在**结果定下之前**做出判断，并且发出提交。所以 `currentFocusedInput` 这段判断应该移到 `FillSequence` 里，作为提交步骤的一个分支，不要在 fill 里反过来调用 `UiEffect`。否则"附带事实"和"决定是否派发"就会混在一个函数里。这只是提醒，不是新增建议。

## 三、点击、勾选、填写、滚动几条路径之间的重复

能合并的有两段，其余不该合并。

### 甲-5 两个收尾辅助函数
- 位置：`:149-159`（advertised）、`:205-210`（touch）、`:397-404`（key）、`:419-450`（range）、`:523-565`（sendAction）、`:593-614`（rowCheck）、`:700-716`（fill finish）。
- 现状：每处都是 `before = cached()` → 派发 → `remember` → `settle(...)` → `UiEffect.apply(observed.appliedTo(x), before, run.observation, target(+ref), args?)` → `remember`。range、sendAction、rowCheck 三处还多一段完全相同的"派发返回 done 时先记成 UNKNOWN '…verification pending'，再 awaitValue → verifiedResult → remember"。
- 建议：
  (a) `observeEffect(run, before, result, target, start, checkedIdentityEnded, originalTarget)`，7 处改调它；
  (b) `verifyDispatched(run, result, pendingReason) { awaitValue(...) }`，3 处改调它。
  `UiEffect.apply` 的 `args` 改成总是传 `run.args`，并去掉可空：`addObservedTarget` 只对 `check`、`uncheck`、`fill` 起作用（`UiEffect.kt:179-185`），而现在不传 `args` 的几处，命令分别是 click（touch）、action、reveal、key、type、range，所以总是传不会改变结果。每处的 `start`、`originalTarget`、`until` 照原样作为参数传入。rowCheck 不传 `originalTarget`，sendAction 传的是不带 ref 的 `current`（`UiPostAction` 只用地址，不用 ref），这些差异都保留，不算行为改变。
- 收益：约少 50 行；以后新加一种节点动作只要"准入 + 派发 + 调这两个函数"，不会漏掉某一步 `remember`（漏了，超时时报出的已执行前缀就会错）。
- 风险：要逐处核对参数没变。工作量中；验证用 JVM 测试，加上 `WireContractTest`。

**不该合并的部分**：
- 准入各不相同：fill 要求输入焦点；勾选可以改去点行；range 要核对根地址；scroll 要选路由；touch 和 key 不检查动作。
- 截止各不相同，见第二节和丙-2。
- `performAction` 的 6 个分支（`:244-256`）已经是最小的分发。

## 四、三种输入通道和借用粘贴

三种通道：
- 无障碍动作：`invokePlatform`，被 fill、check、click、ime、action、select 和粘贴共用，是唯一的派发口。
- 触摸注入：`PointerGesture` 加 `PointerPlan`，用于 `tap`、`swipe`、`pinch`、`click --touch` 和截图坐标点击。
- 按键注入：`KeySequence` 加 `KeyPlan`，用于 `key` 和 `type --via keys`。

使用：`tap` 21 次、`swipe` 20 次、`pinch` 2 次、`click --touch` 2 次、`key` 10 次、`type` 6 次（全部是 `--via keys`）、`ime` 15 次（统计脚本见附录，共 70 次运行）。

`KeySequence` 和 `PointerGesture` 各自维护一份几乎相同的进度账：attempted、returned、successful、last、inFlight、failure、stop、possibleDown、omitted，各约 40 行。两份已经开始走样，见乙-4。

### 乙-1 借用粘贴（冻结块之一）
- **背景**：`type REF TEXT --via paste` 的过程是：先读出并暂存原剪贴板，写入借用的文字并读回确认，再检查目标、发一次 AX PASTE，然后核对文字效果，最后有条件地恢复剪贴板。
- **状态**：borrow 有 7 个状态（not started、reading original、write pending、written、confirmed、unconfirmed、unknown）；paste 有 6 个（not started、pending、done、failed、UNKNOWN、not sent）；restore 有 7 个（not required、pending、skipped、unknown、failed、cleared、restored）。`save()`（`BorrowedPaste.kt:334-367`）用 6 个分支合成最终结果，并给"完成但恢复失败或未知"分别设退出码 1 和 3，这和冻结块之二"完成但退出码不是 0"是同一回事。
- **恢复规则有 6 条**（`:260-312`）：
  1. 没写过就不用恢复；
  2. 读当前剪贴板：读到空，若空是可接受的就跳过，否则记为未知；
  3. 当前内容已经不是借用的内容，跳过；
  4. 原来是空就清空，否则写回原内容；
  5. 写后读回，得出 restored、cleared、failed 或 unknown；
  6. 出错时，调用返回前就被拒绝记为 failed，其余记为 unknown。
- **规模**：主代码有 `BorrowedPaste.kt` 407 行、`UiActions.kt:268-380` 113 行、`ClipboardAccess` 里只供借用的 `prepareBorrow`/`prepareRestore` 约 10 行、`UiBackend.kt:295-296`，合计约 530 行。主机端有 `ui_output.py:141-151, 579-610`（约 45 行），以及 `input_keys.py` 里的校验。测试有 `BorrowedPasteTest.kt` 548 行，主机端测试中约 40 处引用。指引有 `input.md:33-64` 共 32 行，还有 `reference.md:61-62`。
- **使用证据**：70 次运行里 `--via paste` 用了 0 次，`type` 的 6 次全是 `--via keys`。
- **删掉以后做不到什么**：在光标处**插入**（而不是整段替换）按键映射不出来的文字，例如中文和 emoji。`KeyPlan.text` 用虚拟键盘的 `KeyCharacterMap.getEvents`，映射不了就返回 null，结果是 `stop=unmappable`（`KeyPlan.kt:102-117`、`KeySequence.kt:71-74`）。整段替换成任意 Unicode 仍然可以用 `fill`（SET_TEXT）。不支持 SET_TEXT、又要输入非 ASCII 的输入框，两种方式都不行。不过现有命令可以组合出同样的效果：
  1. `clipboard get`（记下原内容）；
  2. `clipboard set TEXT`；
  3. `action REF --action-name paste`：PASTE 不在 `NodeActions.parameterized` 里（`NodeActions.kt:11-25`），名字是 `paste`（`UiSemantics.kt:41`），`action` 命令接受；
  4. `clipboard set 原文`，或 `clipboard clear`。

  组合方式少了"只在剪贴板仍是借用内容时才恢复"的保护和自动的效果核对。
- **选项**：
  - A 不动。好处：插入非 ASCII 文字可以一步完成，剪贴板也有保护。代价：约 530 行主代码和 548 行测试长期维护，还得一直承担"完成但退出码非 0"这一组组合。
  - B 删掉 `--via paste`，在 `input.md` 里写上述四步组合，并提醒调用者"文字会留在剪贴板，要还原"。好处：可删主代码约 560 行（含主机端）、测试约 600 行、指引约 35 行，冻结块之二的触发面也少了一个。代价：调用者需要多跑 3 条命令，恢复和核对由调用者自己负责。
  - C 保留能力，把恢复砍到最简：恢复只看"当前内容仍是借用标记就写回或清空，否则不动"，不再写后读回，恢复状态只留 restored、skipped、unknown 三个，退出码统一为 3。好处：`cleanup` 和 `restoreOriginal` 约少 60 行，测试约少 150 行。代价：`--json` 里 `restore` 的字段和状态词会变，指引也要改；状态机主体还在。
- **推荐 B**：没有实际使用，组合方式能覆盖同样的场景，删掉的是全块最重的一段状态机。如果用户认为"插入中文"以后一定会常用，就选 C。

## 五、`UiEffect.kt` 和 `observedControl`

### 乙-2 `observedControl` 留不留
- 背景：勾选结果未知、本地核对又看不到时，在最终观察里找"唯一可能是原控件"的节点，附上它的 ref 和勾选状态（`UiEffect.kt:180-183, 188-239`，约 57 行）。主机端 `ui_output.py:326-327`，测试 `UiEffectTest.kt` 5 处，指引 `actions.md` 1 句，契约样本 1 处。
- 证据：70 次运行里 check 和 uncheck 结果未知共 7 次（check 4 次、uncheck 3 次），原因都是"Current window root is unavailable"，也就是切换后窗口重建。`observedControl` 只附上过 1 次（`r8-targeted-theme-01` 第 28 条 uncheck）。调用者下一条命令是 `snapshot`（第 29 条），和第 15 条没附上时（第 16 条也是 `snapshot`）一样，没有省下一步。
- 选项：
  - A 不动；
  - B 删掉，`addObservedTarget` 只留 fill 一支；
  - C 保留，但只在完整观察里放宽匹配条件。C 会增加规则，不推荐。
- **推荐 B**：可删约 60 行加 5 处测试；`UiEffect` 回到"只比较原对象前后字段"这一件事。代价：窗口重建后，调用者需要自己 snapshot 一次，而证据显示调用者本来就会这么做。等第 2 项把 `focusedInput` 的判断移进 fill 流程（见第二节的提醒）以后，`addObservedTarget` 整个函数都可以删掉。

`UiEffect.compare` 和 `fieldDifferences` 结构清楚，不要动。`UiEffect.root`（`:370-383`）和 `FreshNodes.kt:91-104` 的 `nodeRootAddress` 是同一个遍历，只差一个 `gapBefore` 条件。可以合成一个函数、用参数区分，约少 12 行，算甲类小项，顺手做即可。

## 六、旧引用找回（`UiRefRepair.kt`、`FreshNodes.kt`）

**规则能用四句话讲清楚**：
1. 第一次尝试确定没有发出、并且失败原因是目标变了时，才重新采样一次，并且最多一次（`:15-56`）。
2. 候选节点必须包名和角色相同、名字都完整且不冲突、行标签不冲突，并且名字和资源 ID 至少有一项相同。
3. 打分规则：每项相同的锚点（名字或资源 ID）8 分，类名相同 3 分，行标签相同 3 分，共有动作每个 2 分（最多算 2 个）。只有一项锚点时，还需要共有动作、位置相近或类名加行标签相同中的一项作为旁证。
4. 取最高分，第二名差不到 2 分就报歧义。

`FreshNodes` 只负责对原对象做一次新鲜读取，加上父链和子节点，职责单一，写得好。

**权重实验**：我用 Python 照抄了 `match`/`select`（`S/agents18/150/ablate.py`），在 21 组样本上逐项去掉条件：
- 去掉"行标签 +3"，`Files30-returned-0/1/2` 三组会失败；
- 允许"差 0 分也选"，7 组歧义样本会失败；
- 去掉"类名 +3"、"共有动作 +2"、旁证要求、行标签冲突排除中的任意一项，或者把所有权重都改成 1、门槛改成 1，21 组**全部仍然通过**。

手写的单元测试 `UiRefRepairTest.kt:12-97` 保护的是"位置相近可以作旁证"和"多一个共有动作就能分出高下"，没有一个测试依赖类名权重。

### 丙-1 找回权重瘦身，放到以后
类名权重和行标签冲突排除，样本和测试都证明不了它们有用。但改动会改变"选中哪个节点"，属于可见行为。运行证据里能看到 7 次找回失败（首行是"No current target matches the original ref signature"，r9 3 次、r8 4 次）；找回成功在默认输出里不显示，次数无从统计。没有成功样本，不宜在发版前动权重。发版后可以在找回成功时输出 `method=signature`，收集数据后再删类名权重。

## 七、三种"滚到某处"的能力

- `scroll REF DIR`（142 次）：一次滚动动作，走 `sendAction`。
- `scroll-until`（47 次）：反复滚动直到选择器命中，走 `UiScrollUntil` 加 `ScrollProgress`（共 329 行），派发复用 `awaitAction`/`invoke`。
- `reveal REF`（5 次，其中 1 次 `actionUnavailable`）：对已在树里的节点发 SHOW_ON_SCREEN，再等它可见（约 40 行）。

三者机制不同，`reveal` 只在"节点已经在树里但不在屏幕上"时和 `scroll-until` 有一点重叠，代码量也小。**不动**。`ScrollProgress` 把每一步的状态集中在一个类里，写得好。

## 八、死代码、只被测试调用的函数和重复字段

- 对本块 18 个文件的每个函数做了"主代码中除定义外的引用次数"统计（grep），**没有找到主代码零引用的函数**。
- `UiEffect.compare` 在主代码里只被 `apply` 调用，但它是公开的，测试直接调用了 10 次，测的是内部实现。不必改。
- `requireCurrentInputFocus` 放在 `UiActions` 里，但只有 `UiSelection` 使用，已并入甲-4。

### 乙-4 两个进度对象里同名字段不一致（小）
- `KeySequence.kt:193-195`：`"returned" to returned` 和 `"syncReturned" to returned` 是同一个值写了两遍。`PointerGesture.kt:314` 里的 `syncReturned` 则是另一个计数（只算同步发送的）。主机端不读 `syncReturned`（`.py` 中 grep 不到），只有 `--json` 输出里看得到。
- `successfulPrefix` 和 `omitted.from/through`：按键从 0 开始数（`KeySequence.kt:194, 202`），手势从 1 开始数（`PointerGesture.kt:313, 324`）。
- 选项：A 不动；B 删掉按键的 `syncReturned`，两边统一从 0 开始数（需要更新契约样本）。推荐 B，但优先级低，可以和丙-4 一起在发版后做。

## 九、错误处理

`Rejected` 到结果的转换路径是一致的：找回入口用 `run.failure`（`UiRefRepair.kt:29-31`），fill 用 `FillProgress.fail`，粘贴用 `clipboardProblem`，核对轮询把异常收成 `verificationError`。下面两类情况是同一种失败给出了不同的原因码或不同的等待。

### 乙-3 目标没有公布所需动作时，点击会等满时限
- 现状：滚动在目标可见、可用但没有路由时，立刻报 `routeUnavailable`（`UiActions.kt:1068-1071`）。点击在目标可见、可用但没有公布 CLICK 时，`awaitAction` 会一直轮询到时限用完，才报 `notReady … does not expose the click action`。reveal 没有 SHOW_ON_SCREEN、粘贴没有 PASTE 时都立刻报 `actionUnavailable`（`:137-142, :318-320`）。
- 证据：`r7-new-02-retry1` 的 `click --name Search` 用了约 4.8 秒（整条时限）才返回 not sent。
- 选项：
  - A 不动：有的应用加载完才挂上点击动作，等一会儿有意义；
  - B 可见、可用但没有该动作时立刻失败，原因码仍是 `notReady`，只改变等待时间；
  - C 立刻失败，并改用 `actionUnavailable`，和 reveal、粘贴一致。
- 推荐 B。不改原因码，省掉无效等待。是否有"稍后才挂上动作"的应用，需要设备确认。

### 丙-3 "不是输入焦点"有两个原因码
- `inputFocus`：`requireCurrentInputFocus`（`:73-83`）、`readOriginal` 的焦点窗口检查（`:1035-1037`）、`UiSelection` 聚焦失败。
- `notReady`：`awaitInputFocus` 超时（`:1093`）、`NodeActions.requireReady` 的 ime（`NodeActions.kt:111`）、粘贴 `ready()`（`:317`）。
- 码表里 `notReady` 的说明本身已经写了"或建立输入焦点"（`contract/reason-codes.json:77`），两个码对调用者的意义重合。合并要改原因码，属于码表冻结块，交给码表子评审一并考虑。

### 丙-2 勾选核对用整条时限，fill 和 range 用稳定窗口
`sendAction:545` 和 `rowCheck:601` 调 `awaitValue` 时用默认的 `until = deadline`；`setRange:432` 和 fill `:786` 用"派发时刻 + 稳定窗口"。指引只写了 fill 共用稳定窗口（`actions.md:166`）。结果是勾选没有变化时会等满时限。这是可见的时间行为，又缺少证据（7 次勾选结果未知都是读根节点失败，读失败会立刻结束），放到以后。先确认是否有意，如果是有意的，就在 `sendAction` 旁边加一句注释。

### 丙-4 按键和手势的进度账合并
两份约 40 行的进度账合成一个 `InputProgress` 类。好处：去掉第八节那种走样。但涉及注入时序，要上设备验证，发版后再做。

## 十、写得好的地方（不要动）

- `FillProgress.kt`：三步聚合规则集中在 `aggregate`，`sent` 标记只在 `started` 里置位，清楚。
- `UiAction.kt`、`NodeActions.kt`：枚举加三个判断函数，新增动作的入口明确。
- `invoke`/`invokePlatform`：唯一的 AX 派发口，`dispatchInput`（标记开始派发）只在这里调用。
- `UiRefRepair.perform`：只找回一次，条件写在一个函数里。
- `FreshNodes`：一次新鲜读取只做一件事。
- `UiScrollUntil` 加 `ScrollProgress`、`UiSelection`：独立的类加独立的进度对象，正是甲-4 要效仿的写法。
- `PointerPlan`：纯计算，好测试。

## 十一、新维护者要改这一块，会碰到什么

**"fill 多一种核对方式"**：要改 `FillSequence.fill`、`awaitValue`、`UiVerification.evaluate`，可能还要改 `FillProgress`（如果步骤数据有新字段）、`UiEffect.focusedInput`（它按字符串读 `data.fill.data.verification`）、主机端 `ui_output.py`、`contract/wire-contract.json` 及两端契约测试、`skills/androidctl/actions.md`，大约 7 到 8 个文件。最容易踩的坑：
- 每个阻塞等待之前都要先 `run.remember(result())`，否则超时时报出的已执行前缀不对；
- `sent` 只能在派发回调里经 `progress.started()` 置位；
- 截止用两种时钟算，JVM 测试测不出稳定窗口（甲-1）；
- `UiEffect` 按字符串路径读 fill 的步骤结构，改字段名不会有编译错误。

**"加一种新的节点动作"**：要改 `UiAction`（枚举、`notReadyReason`、`alreadySatisfied`、`verifiesValue`）、`performAction` 的分支、`invoke` 的参数包（如果带参数）、`NodeActions.parameterized/ordinaryViewActions`、`UiBackend` 路由、主机端命令和输出、契约、指引，大约 8 个文件。最容易踩的坑：收尾的 settle、effect、remember 在 7 处各写一遍，照抄时很容易漏掉一步（甲-5）；`locatable` 和 `platformName` 这类派生属性也容易忘改。

## 附：证据和脚本（都在 `S/agents18/150/`）
- `ev.py`：70 次运行的命令构成，以及 `--via`、`observedControl`、`focusedInput`、找回失败等标记的计数。
- `codes.py`：按命令统计首行原因码和结果未知的次数。
- `ablate.py`：在 `ref-repair-pools.json` 的 21 组样本上逐项去掉找回权重。运行方法：`python3 -I ablate.py <pools.json>`。
- 说明：主评审给的是 68 次，按目录前缀实际找到 70 个运行目录（r9 22 个、r8 48 个），计数以 70 为准。
