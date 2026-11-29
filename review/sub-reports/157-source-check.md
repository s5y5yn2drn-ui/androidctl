# 任务书 157：第九轮决定文件的位置、做法要点和风险提示，对照源码核对

核对对象：`/home/user/androidctl/review/androidctl-r9-decisions.md`（下称"决定文件"）第二节 16 条、第三节 13 项、第五节七段、第十节八条。
源码 `S/r9/prod`（`89c9675`，工作区干净），docs `S/r9/docs`。下文设备端路径省略前缀 `android/app/src/main/java/com/rainng/androidctl/`，设备端测试省略 `android/app/src/test/java/com/rainng/androidctl/`，主机端省略 `androidctl/src/androidctl/`，指引省略 `skills/androidctl/`。
全程只读，设备端只读了源码（这里没有 SDK），需要设备才能确认的标"需设备"。

## 结论（先看这里）

1. **位置写错 2 处**：第 11 条的 `UiEffect.kt:180-183`、`:188-239` 指的是别的函数（正确是 `:30-32`、`:36-51`、`:53-104`）；第 13 条的 `ActivityLaunch.kt:458-502` 把要保留的 `recordMovement`（`:479-529`）也框进去了。
   另有 1 处不准：维甲-10 的五个"回复丢了"位置都指向 `try` 起始行，比真正的 `uncertain(...)` 早两行。
   第 5 条说 `test_wire_contract.py:1426` "要改"，其实改完它不会失败（现有完成样本里没有一个是不带包名的 `--url`），需要的是补样本或补测试。
2. **位置漏写的很多，集中在删除类**。最要紧的三处：删 `--via` 会连到设备端 4 个文件（`KeyPlan.kt:56-60`、`UiRun.kt:68`、`UiPostAction.kt:244`、`SystemActions.kt:103`），不改设备端的话 `type` 会直接抛错；删 `--any-of` 后契约样本 `screen-change-directory-without-scope` 也用了 `anyOf`，要改写而不是删；删 `--extra` 会牵动 9 个 `open` 契约样本的请求和一个只能靠附加数据才测得到的"中文不回显"断言。
3. **第 13 条还漏了两处调用者看得见的输出**：`session close` 的首行摘要 `app.py:279-310` 按四类逐类打印；会话到期的原因文字 `SessionExpiry.kt:19-37` 也按四类分组。
4. **做法要点没有不可行的，但有三处要先定细节**：第 2 条补发提交时，新输入框还没有引用，派发要拿到它自己的节点句柄（现在的提交步骤用的是原输入框的句柄 `node`），"值为空不做"在源码里还没有任何判断；第 8 条 `change` 字段的形状没定，`--json` 有两条输出路径；第 4 条要说明标题被截断时怎么算（现有测试 `PostActionFactsTest.kt:270-271` 断言截断时仍报"已变化"）。
5. **顺序上**：第十节第 4 条说夹具搬家"可以提到第一段之前做"，事实部分说错了一半（6 个夹具里只有 4 个被契约测试借用），而且并不需要提前，提前反而要白搬两个随后就删的夹具。另外，第三段把维甲-4 的 7 处收尾合并时要保住每处的 `originalTarget`，否则第四段的链接降级会悄悄失效。

---

## 一、第二节 16 条

### 第 1 条：`fill` 确认输入焦点，第一次读用整条命令时限

- **位置**：`UiActions.kt:1078-1094`（`awaitInputFocus`）、`:853-855`（`inputFocusDeadline`）、`:803-813`（`submit` 开头，`:813` 调用）都对。
  **漏了"聚焦之后那一处"的调用点**：`focus()` 里的 `UiActions.kt:743`（`awaitInputFocus(run, node, original, until = inputFocusDeadline())`）。
  两种触发都走同一个 `awaitInputFocus`，所以改函数本身就能同时修好；但测试要两处各补一条。
- **现状确认**：`awaitInputFocus` 的循环条件是 `run.budget.remaining(until) > 0`（`:1086`），期限已过就一次都不读，直接抛 `notReady`。
  `awaitValue`（`:874-876`）和 `awaitReveal`（`:174-178`）已经各有一份"第一次读用 `run.budget.deadline`"的写法，维甲-3 说的"已有两份"属实。
- **原因文字**：默认文字在 `:1085`（"not ready within the request budget"）。
  两端测试和契约里都没有断言这句话（全仓 grep 无命中），改文字不会弄坏测试。注意 `awaitAction`（`:1054`）和 `awaitFocusedFill`（`:1101`）也用同一句，只改 `awaitInputFocus` 在 `until < deadline` 时的那一句即可。
- **其他调用者**：`awaitInputFocus` 还被 `UiActions.kt:309`（借用粘贴，第一段删掉）、`:394`（`keyOnTarget`）、`UiSelection.kt:40` 调用，它们都用默认 `until = deadline`，首读规则对它们没有影响。
- **测试**：`UiActionsTest.kt:16-29` 断言"期限已过不读平台"，要改（见第十节第 2 条）。改后首读会真的去读平台，这条测试要换成带假平台的夹具，不能只改断言。

### 第 2 条：焦点移到别的输入框时自动补发提交

- **位置**：`UiEffect.kt:106-158` 对（`focusedInput` 106-130、`currentFocusedInput` 132-149、`visibleFocusedInput` 151-158）。
  `UiActions.kt:654` 是 `performSteps` 起点，对。主机端 `ui_output.py:323-331`（`observed_target_facts`，实到 `:332`）对。
  `actions.md:161-166` 对。
- **漏写**：docs `reference/ui.md:67` 写着"若回执明确给出新焦点框的 ime REF 下一步，由调用者执行，产品不自动提交"，要改；`SKILL.md:62-63` 讲 `ime FIELD_REF` 的那句看一眼是否还要。
  契约：现有 `actionResults/fill-focused-input`（设备端由 `WireContractTest.kt:1721`、`:1724` 生成，夹具 `FocusedInputFixture` 在 `UiEffectTest.kt:57`；主机端 `test_wire_contract.py:267`、`:1045-1060`）保留给"不满足"那一路，"补发后完成"要新加一份样本。
  设备端测试 `UiEffectTest.kt` 里 `focusedInput` 相关 7 处。
- **流程在哪一步知道"原输入框不见了"**：`fill()` 派发后，`awaitValue` 读原输入框，读到 `visible=false` 就返回"不可观察"（`UiActions.kt:888-890`、`:898`），`fill` 这一步记成 UNKNOWN（`:792`、`:798`）。
  随后 `performSteps` 因为 `fill` 不是 DONE 直接返回（`:662`），不进入 `submit`。
  **值在哪个输入框**现在只在 `finish()` 里 `settle` 之后、由 `UiEffect.apply` 用最终观察算出（`:700-713`）。
  所以要在结果定下之前判断，只能在 `:662` 这里加一个分支，并且此刻手里没有新界面。
- **拿新界面的两种办法和代价**：
  - 甲法：用平台的"当前输入焦点"直接读一个节点（`requireCurrentInputFocus` 已经这样做，`UiActions.kt:75-77` 的 `node.findFocus(FOCUS_INPUT)`），再用 `FreshNodes` 读它的事实。
    只多一次跨进程读，便宜；而且拿到的就是可以派发的 `AccessibilityNodeInfo`。缺点是"唯一"变成平台语义（输入焦点本来就唯一），和现在 `currentFocusedInput` 按整棵树数"带 focused 的可见可编辑节点"不完全相同，网页里两者可能不一致（需设备）。
  - 乙法：调 `ui.capture(run)` 读整棵树，再复用 `currentFocusedInput` 的判断。
    判断和现在完全一样，但多一次整树采集（重网页上可能接近一个观察窗口），而且 `sample` 有取样间隔约束（`UiBudget.kt:64-74` 的 `beginSample`），会推迟随后 `settle` 的第一份样本。
  - 第十节第 1 条只说"放进 fill 流程"，建议写明用哪一种。评审方倾向甲法加一个"同窗口"核对。
- **派发能否复用现有提交步骤**：不能原样复用。`submit()` 的 IME 分支用的是原输入框的句柄 `node`（`:844`），预检 `awaitInputFocus(run, node, submitOriginal, ...)` 读的也是原输入框（`:813`），身份核对用 `submitIdentity`（原输入框）。
  要把"目标句柄、目标事实、报告用的引用"三样做成参数。`submitSelection`（`:1146-1157`）可以直接对新输入框的事实调用：有 IME 动作走 IME，否则只有已知单行才按回车。
  **建议只允许 IME 那一支**：回车是按键注入，送到当时的焦点窗口，而这时焦点刚刚自己跳过一次；现有的 `next=ime` 提示也只在 `UiAction.IME.ready(current)` 时给出（`UiEffect.kt:125`），两边条件一致更好解释。
- **派发后的核对和观察**：`progress.record(FillStep.SUBMIT, submitted)` 之后照旧进 `finish()`；因为 `submitSent` 为真，`settle` 从派发后开始计时（`:702`），这条不用改。
  但 `fill` 这一步必须改记成"已核对一致"，并把 `verificationTarget` 指向新输入框，否则主机端 `change_summary` 看到 `verification=unobservable` 会把整条压成 `change=unknown`（`ui_output.py:494-505`），首行和结果词对不上。
- **引用**：第九节第 1 条要求回执写新输入框的引用。引用是在发布观察时编号的，判断时那个节点还没有引用。办法：派发时记下它的地址（窗口号加 `sourceId`），`settle` 之后在 `run.observation` 里按地址找回引用（`UiEffect.sameAddress` 的写法，`UiEffect.kt:229-233`）；找不到就只报地址。
  主机端首行要新增一个事实（例如"提交发到 eN"），`observed_target_facts` 现在只会写"值在 eN"和 `next=ime`。
- **第九节第 1 条排除情形在源码里对应什么**：没带 `--submit`——`progress.hasSubmit`（`UiActions.kt:662`）和 `UiEffect.kt:123`；密码框——原输入框 `UiEffect.kt:120`、新输入框 `:145`（另外原输入框是密码时 `fill` 记 DONE 加不可观察，`UiActions.kt:777-781`，根本不会走到这里）；新输入框不能接受提交——`submitSelection` 抛 `submitUnsupported`（`:1146-1157`）或 `UiAction.IME.ready`；**值为空——源码里没有任何判断**，`UiVerification.textState` 在值为空、刚写过、有提示文字时还会把"显示提示文字"当成空（`UiVerification.kt:57-61`），所以这是要新写的条件，不能指望现有逻辑。
- **漏掉的危险情形**：
  1. 输入法窗口和其他窗口：`currentFocusedInput` 只看 `windowId == 原窗口` 的节点（`UiEffect.kt:137`、`:143`、`:155`），输入法窗口自然排除。用甲法时要补同样的窗口核对。
  2. 值很短、碰巧相等：原输入框只是滚出屏幕（`visible=false` 同样算"不可观察"，`UiActions.kt:889-890`），焦点却在另一个本来就有同样内容的输入框（例如"确认邮箱"），就会被当成匹配并自动提交整张表单。
     建议加一条：新输入框在动作前的快照（`FillSequence.before`，`:643`）里不存在，或者存在但值不同。
     这能证明值是这次填进去的。
  3. 原输入框仍在、只是看不见：建议要求原输入框在新读到的界面里已经不在（地址找不到），而不只是 `visible=false`。

### 第 3 条：`open --url --package` 的首页半句

- 位置 `SKILL.md:57`（"Use `open --url URL` to open a URL."）对。只改指引，源码无连带。

### 第 4 条：点链接后标题没变就降级

- **位置**：`UiPostAction.kt:353-371`（`navigationSettlement`）对；`NodeFacts.kt:103` 读 `AccessibilityNodeInfo.targetUrl` 对；`ObservedChange.kt:229` 是窗口目录比较的字段表，含 `title`，对。
  窗口标题来自 `NodeFacts.kt` 里 `window.title`（`limitedText`，带 `titleTruncated`）。
- **Chrome 的窗口标题是不是页面标题**：是。两轮运行记录里首行 `screen` 的标题形如 `Chrome Beta: New tab`、`Chrome Beta: Results for ...`（数过 `r8-*` 的 `child.stdout`）。另有 6 次没有标题。
- **标题比较要定两件事**：标题被截断（`titleTruncated=true`）时算"不知道"，不能降级——现有测试 `PostActionFactsTest.kt:270-271` 正好断言"截断时报 changed"；前后都没有标题时，建议也不降级。比较应限定在被点节点所在窗口。
- **`originalTarget` 是否一定带得进来**：点击的三条路径都传了。按引用或选择器点击走 `sendAction`，传的是 `current`（新读的原节点，含 `targetUrl`，`UiActions.kt:554`）；`--touch` 走 `touch`（`:209`）；`action` 走 `advertisedAction`（`:158`）。
  不传的只有 `rowCheck`（`:604`），它是勾选命令，不在导航命令表里（`UiPostAction.kt:230`）。
  **风险在第三段的维甲-4**：7 处收尾合成一个函数时，若有一处把 `originalTarget` 弄丢，链接降级就悄悄不生效，测试也不一定发现。
- **只认被点节点自己的 `targetUrl`**：点到链接里面的文字子节点时，地址在祖先上，规则不触发。是否接受这一点，建议写进做法要点（需设备看 Chrome 实际把可点节点放在哪一层）。
- **同页锚点**：标题不变，必然降级，结果是下一次 `find` 先重读一次，源码上不需要特殊处理，只是多一次读取。
- **"下次 find 先重读"的标志**：会置位。`UiSnapshot.kt:113-115` 在 `settle` 不是 `changed`/`unchanged` 时置 `refreshBeforeFind`，降级后是 `unsettled`。决定文件第十节第 3 条属实。
- **漏写**：docs `reference/ui.md:113` 正是列导航降级规则的那一条，要加一句；测试 `PostActionFactsTest.kt:247-272` 一组链接用例可以直接扩展（`node()` 夹具默认 `targetUrl` 为空，`UiTestSupport.kt:58` 起，现有用例不受影响）。
  契约样本里带非空 `targetUrl` 的只在 `raw`/`projected` 两节，不涉及动作结果，第四段不需要重新导出。

### 第 5 条：`open --url` 完成且没给包名时，首行写处理者

- **位置**：`ui_output.py:77-80`（`SUCCESS_FIELDS`）对；`ActivityLaunch.kt:208-212`（`handler`）对。
- **做法上要注意**：`handler` 是整个对象（`prepared.resolved?.json()`），加进 `SUCCESS_FIELDS` 会把整个对象 JSON 打进首行，不是"包名"。
  要在 `launch_facts`（`ui_output.py:296-320`）里单独写一条，条件是 `requested.intent` 有 `url` 而没有 `package`（主机端 `activity_intents.request_facts`，`activity_intents.py:192-213`）。
  不能只按"没有包名"判断：`open-alias`、`open-delivered`、`open-virtual`、`open-multiple-match`、`open-move-existing` 都是不带包名的完成结果，它们走的是 `--action`，按第九节第 2 条不该打印。
- **测试**：`test_wire_contract.py:1426` 断言"完成时首行没有 `handler`"。现有 16 个 `open` 样本里没有一个是"完成、带 `--url`、不带包名"（`open-video` 有包名，`open-resolver` 未发出），所以改完这条断言**不会失败**。
  需要补一个主机端用例或一份契约样本，并把这条断言改成按条件判断，否则新行为没有测试保护。

### 第 6 条：首行再清一次

- **位置核对**：`:166-177`（`scroll-until` 找到时裁剪 `match`）对；`:338-352`（`scroll_search_facts` 里的 `direction`、`container`）对；`:79` 对；`:211-244`（`reason_facts`）对；`:463-533`（`change_summary`，其中 `:497-501` 是那句约 75 字符的 "takes precedence" 解释）对。
- **漏写**："重复的原因"一半在 `value_facts`（`:613-634`，打印 `verificationError`，与顶层 `reason` 同句），"提交没有发出的三个字段"在 `step_facts`（`:636-660`，`submit=not sent, reason=..., sent=false`）。
- **"只留步数和找没找全"要说清楚**：现在找到时首行有 `completedSteps`、`direction`、`container`、`stop=found`、`match={matches,refs,complete,unknown,scope}`。
  建议明确保留 `completedSteps` 和 `match` 里的 `complete`/`unknown`，删 `direction`、`container`、`scope`、`stop`。
- **要改的断言**：`test_result_output.py:152-165`（`direction`、`container`、`match.scope`），`test_wire_contract.py:1199-1209`；`open` 的 `permissionPromptError`：`test_wire_contract.py:1458-1463`（三个 `open-permission-error-*` 样本，其中两个是完成）；结果未知：`test_result_output.py:394-410`、`:1148-1155`，`test_wire_contract.py:185-187`。
  与子评审"每处首行改动约 2 个测试失败"的实测一致。docs `reference/ui.md:116` 讲 `scroll-until` 找到时的字段，看是否同步。

### 第 7 条：`run snapshot.;` 去句号

- 位置 `ui_output.py:192` 对。唯一断言在 `test_result_output.py:371`；`test_observation_files.py:1789` 只断言"不出现"，不受影响。指引和 docs 里没有这句。

### 第 8 条：`--json` 加 `change`

- **位置**：`ui_output.py:463-533` 对，入口是 `result_line` 的 `:125-130`。
- **`--json` 走哪条路**：`ui_client.print_delivery` 在 `as_json` 时只调 `output.json(result_wire(result))`（`ui_client.py:1134-1135`），根本不经过 `result_line`。
  另一条是交付失败时抛 `CommandFailure`，由 `app.py:1076` 起的 `main` 输出。所以字段必须在进入 `print_delivery` 之前写进 `result.data`（例如 `UiClient.request` 末尾 `ui_client.py:181-186` 那一带，或 `finish_delivery_result`），两条路才都有，首行也从同一处读。
- **会不会弄坏"JSON 与回执一致"的断言**：`result.wire() == before` 一类断言有 `test_wire_contract.py` 6 处、`test_result_output.py` 6 处、`test_input_keys.py` 4 处、`test_display.py` 1 处，它们都是"直接把契约样本交给 `result_line`，再断言 `result.wire()` 没被改"。
  只要 `result_line` 只读不写就不受影响；反过来，这些测试的样本里没有 `change` 字段，`result_line` 要么在缺字段时自己算（保留 `change_summary` 作纯函数），要么测试统一先跑一遍那个函数。
  建议前者。
- **形状没定**：`change_summary` 返回的是拼好的字符串，并且按 `concise`（结果是不是完成）丢掉括号里的说明。
  建议 `--json` 里放结构：`{"state":..., "at":[...], "notes":[...]}`，不随结果词裁剪；首行再按现在的规则裁剪。
  测试 `test_ui_receipts.py:68-72` 直接测 `change_summary`，要跟着改。

### 第 9 条：按键和手势进度字段统一

- **两边现在各从几数**：按键从 0（`KeySequence.kt:193` 的 `successfulPrefix=[0, n-1]`，`:202` 的 `omitted.from=0`）；手势从 1（`PointerGesture.kt:313` 的 `[1, n]`，`:324` 的 `from=1, through=omitted`）。
  按键里重复的是 `syncReturned`（`KeySequence.kt:194`，与 `returned` 同值）。
  手势的 `syncReturned` 是同步返回数，和 `returned` 不同，不能一起删。决定文件的 `:193-195` 多框了一行 `lastReturned`，无害。
- **主机端**：主代码一处都不读这些字段（grep 无命中），所以只在 `--json` 可见，属实。
- **契约**：15 份样本带 `successfulPrefix`：按键 10 份（`wakeResults` 1，`compoundResults` 的 `enter-*` 2，`actionResults` 的 `key-up-failure`、`chord-done`、`type-*` 等 7），手势 5 份（`node-touch`、`coordinate-touch`、`timeline-dual`、`timeline-failure`、`timeline-pending`）。
  手势 5 份数值变，按键 10 份删 `syncReturned`。
- **测试**：设备端 `PointerGestureTest.kt:203`、`:230`、`:356`（取 `successfulPrefix[1]`，数值各减 1）、`KeySequenceTest.kt:317`（断言 `syncReturned`）；`KeySequenceTest.kt:212`、`DeviceWakeTest.kt:69`、`:113` 是按键，不受影响。
  主机端 `test_wire_contract.py:101`、`:842`、`:861` 都是按键，不受影响。

### 第 10 条：删借用粘贴（`type --via paste`）

- **已列且正确**：`BorrowedPaste.kt`（407 行）；`UiActions.kt:268-380`（`paste` 与 `NodePasteTarget`）；`ClipboardAccess` 只供借用的两个入口是 `prepareBorrow`（`ClipboardAccess.kt:38-41`、`:99-105`）和 `prepareRestore`（`:43`、`:107`）；`ui_output.py:141-151`、`:579-607`；测试 `BorrowedPasteTest.kt`（548 行，20 个用例）；`input.md:33-64`、`reference.md:61-62`。
- **漏写的设备端主代码**：`UiBackend.kt:295-296`（按 `via` 分流）；`ClipboardAccess.kt:48-51`（`PreparedClipboard`，只给借用用）；`KeyPlan.kt:56-60`（`via` 校验和"paste 需要 REF"）。
- **删掉 `--via` 参数本身会连到设备端（最要紧）**：设备端有 4 处读 `via`：`KeyPlan.kt:56` 要求 `via` 是 `keys` 或 `paste`，否则拒绝；`UiRun.kt:68` 对 `type` 调 `args.getString("via")`，缺字段会直接抛异常；`UiPostAction.kt:244` 用 `via == "keys"` 决定 `type` 是否用"当前样本作基线"（缺字段就悄悄变成另一种观察，是可见行为变化）；`SystemActions.kt:103` 在结果里写 `via="keys"`。
  两种做法选一：主机端不再暴露 `--via`、但在线上仍发 `via:"keys"`（设备端不动，最省）；或者两端一起删。
  决定文件第九节第 3 条只说"参数一并去掉"，要补一句选哪种。
- **漏写的主机端**：`ui_commands.py:1100-1135`（`type` 的帮助、`--via` 选项、报错示例）；`input_keys.py:56-80`（校验与报错示例里的 `--via`）；`ui_client.py:70-72`（`requested.via`）；`ui_output.py:157-160`（首行 `via=`、`textLength=`，删参数后要决定首行还印不印 `via=keys`）。
- **原因码**：只为借用粘贴存在、删后没有产生者、必须从 `contract/reason-codes.json` 删掉的是 `clipboardTransfer`（唯一产生处 `BorrowedPaste.kt:218`）和 `clipboardUnconfirmed`（`BorrowedPaste.kt:174`）。
  `clipboardUnavailable` 还由 `ClipboardAccess.kt:205` 产生，保留。登记测试 `test_reason_codes.py:168-191` 是双向的，漏删会失败。
- **测试连带**：`UiReceiptTest.kt:293-305`（借用 `PasteFixture`，整条删）；`ClipboardTest.kt:174-179`（假实现里的两个覆盖方法删）；`WireContractTest.kt:116`、`:170`（`pasteResults` 整节）；主机端 `test_wire_contract.py:141`、`:1348-1411`（9 份 `pasteResults`）；含 `--via` 的主机端测试 20 行，分布在 `test_input_keys.py`、`test_text_input.py`、`test_ui_arguments.py`、`test_result_output.py`、`test_wire_contract.py`。
  契约样本：`pasteResults` 9 份整节删；`type-done`、`type-pending`、`type-unmappable` 3 份带 `via`，取决于上一条的选择。
- **漏写的指引和文档**：`input.md:4`、`:17`（"AX Selection"的示例就是 `--via paste`）、`:76`；`reference.md:15`（表格里 `type --via keys|paste`）；`clipboard.md:31`（链接到借用粘贴一节）；`displays.md:43`（"borrowed paste supports virtual"）；`README.md:106-107`。
  docs：`architecture.md:58`、`reference/README.md:15`（"完成但退出码非 0"的例子就是粘贴）、`reference/ui.md:85-93`、`testing/cases.md:35`、`development.md:61`（历史表，可以不动）。
- **组合做法依赖的东西是否独立**：独立。`clipboard get/set/clear` 走 `ClipboardOperations`（`ClipboardOperations.kt:101`、`:117`、`:137` 只用 `prepareWrite`、`prepareRead`、`emptyBasis`）；`action REF --action-name paste` 走 `advertisedAction` → `invokePlatform`（`UiActions.kt:133-160`），按名字解析成 `ACTION_PASTE`（`UiSemantics.kt:41`）。
  `BorrowedPaste.kt` 里没有别处用的公共函数（`clipboardDiagnostic`、`clipboardProblem` 定义在 `ClipboardProjection.kt:155`、`:161`）。

### 第 11 条：删 `observedControl`

- **位置错**：`UiEffect.kt:180-183`、`:188-239` 是 `compare` 的结尾和 `fieldDifferences`，与开关无关。
  正确位置：调用处 `UiEffect.kt:30-32`；分支 `:36-51`（其中开关那支是 `:45-48`）；`observedControl` `:53-73`、`controlIdentityKnown` `:75-84`、`possibleControl` `:86-104`。
  主机端 `ui_output.py:326-327` 对。契约 `check-observed-control` 对（设备端 `WireContractTest.kt:1720`、`:1723`，主机端 `test_wire_contract.py:266`、`:1045-1049`）。
  `actions.md` 那一句是 `:162-163`（与第 2 条的 `:161-166` 重叠，两段要协调着改）。测试：`UiEffectTest.kt` 5 处，夹具 `RebuiltControlFixture` 在 `UiEffectTest.kt:10`；主机端 `test_result_output.py` 2 处。
- **"附带事实的函数还剩不剩"**：第 2 条做完后还剩。不满足自动提交的情形（没带 `--submit`、不能接受提交）仍要报"值在 eN"和 `next=ime`，这正是 `focusedInput`。
  除非把这段判断也整体搬进 `fill` 流程，否则 `addObservedTarget` 和 `apply` 的 `args` 参数要保留，第五节末尾那句的预期要调低。

### 第 12 条：删 `wait --any-of` 和 `--idle`

- **已列且正确**：`UiCondition.kt:296-335`、`:443-451`、`:480-506`、`:190-204`（实为 `:189-205`）；`ui_commands.py:335-392`、`:646-650`；`observations.md:161`、`:163`、`:187-191`。
- **漏写的设备端**：`UiCondition.kt:22`、`:44`、`:91`（条件种类里的 `idle`）、`:31`（`stopsOnRepeatedLimits` 里的 `idle`）、`:34`（为 `idle` 建的 `SettledSamples`）、`:346`（`alternatives`）、`:466`、`:531-532`（`conditions.all {...}` 和"cannot prove absence or idle"）。
  `UiWait` 里整套"多条件列表"的写法（`conditions`、`winner`、`matchedIndex`）也可以收成单条件。
  `SettledSamples.stableWithoutBaseline`（`UiPostAction.kt:315`）还被动作后观察用（`:132`），不能删。
- **漏写的主机端**：`ui_commands.py:616`（帮助"or a flat list of alternatives"）、`:633-639`（`--idle` 选项）、`:665`、`:675-683`、`:693`、`:699`（两句报错提到 `--any-of`）、`:709-710`。
- **"两次撞同一个限制就停"还剩谁**：只剩 `gone`。删后 `stopsOnRepeatedLimits` 等于 `kind == "gone"`，`:466` 的判断和 `:531` 的提示文字只服务 `gone`。
  指引 `observations.md:193-196`（"Unmet gone/idle waits stop..."）要改成只说 `gone`。
- **契约**：删 `idle-loading` 和 6 份 `any-of-*`；**`screen-change-directory-without-scope` 的请求也是 `anyOf`**（`[{"selector":...},{"screenChange":true}]`），它守的是"目录变化在没有范围时也算"，应改写成单个 `--screen-change` 而不是删。
  设备端生成处 `WireContractTest.kt:854-856`、`:924`、`:936`、`:993`、`:1044`；主机端 `test_wire_contract.py:266-274`、`:312`、`:353-359`、`:942-949`、`:1132-1172`。
  测试量：设备端 `UiConditionTest.kt` 约 29 处，主机端 `test_ui_arguments.py` 约 29 处、`test_cli_arguments.py` 7 处。
  原因码：只用 `arguments`，没有专属码，表不变。
- **漏写的指引和 docs**：`observations.md:178-180`（Idle 两句）、`:193`；docs `reference/ui.md:49`、`:120`、`:122`、`:124`、`:126`。

### 第 13 条：后台屏默认归还

- **位置核对**：`DisplayTasks.kt` 对；`TargetManagement.kt:21-61`、`:117-130`、`:298-333` 对；主机端 `app.py:58-75`、`:225-310`、`:890-980` 对；`SKILL.md:29`（实为 `:29-30`）、`displays.md:58-104` 对。
  **`ActivityLaunch.kt:458-502` 不准**：`:458-477` 是要删的 `recordOpenedTasks`，`:479-529` 是要保留的 `recordMovement`，其中只有 `:496`、`:500` 两行（`history.opened.remove`）随之删掉；调用点 `:446` 也要删。
- **"归还"现在怎么做**：`startTaskOnMain`（`DisplayTasks.kt:175-187`）取任务的基组件，带 `NEW_TASK` 在 0 号屏重新启动，再查任务表确认同一 taskId 到了 0 号屏（`:161-162`），确认不了抛 `taskReturn`。
  部分归还那条路是 `returnDisplayTasks` 的 `catch`（`:164-169`：记 `unreturnedTasks`、后面的标 `notAttempted`、状态 `partial`），然后 `refuse(FAILED, ...)`（`:129`），会话和后台屏都保留。
  第九节第 4 条第 2 点说法正确。
- **模式**：现在 `CHECK`、`RETURN`、`DISCARD` 三种（`DisplayTasks.kt:43-64`），改后两种（归还、销毁）。`externalTasks`（唯一产生处 `DisplayTasks.kt:125`）变成没有产生者，必须从原因码表删掉；`taskReturn` 保留。
- **第九节第 4 条六点逐条**：①三处同样处理——属实，关闭（`TargetManagement.kt:39-46`）、替换和接管（`:96-103` 的 `prepareChange` 预检里调同一个 `release`）共用一个闭包，改一处即可；同种 `open --replace` 复用屏幕、不经过释放（docs `ui.md:167`）。
  ②部分归还——属实（见上）。③查询失败——属实，`:102-111`，不带销毁就报未发出。④到期和重启直接销毁——属实，但**到期时的原因文字按四类分组**（`SessionExpiry.kt:19-37` 调 `displayTaskCategory`，写进"Task record: {...}"），并成两组后这段文字会变，决定文件没提。
  ⑤`open` 的两条——属实，`recordMovement` 不动。⑥保留来源——要定字段形状。
- **`--json` 建议形状**：现在是 `openedTasks/movedTasks/foreignTasks/unknownTasks/returnedTasks/unreturnedTasks` 六个数组加 `state`（`clear/discard/blocked/inspectionFailed/returned/partial`）。
  改后可以是 `rescueTasks`（每项带 `source: moved|foreign`）、`destroyedTasks`、`returnedTasks`、`unreturnedTasks`，`state` 去掉 `blocked`。
  **首行也会变**：`app.py:279-310` 的 `task_disposition_summary` 按六类逐类打印 `openedTasks=N` 等，`app.py:255-275` 有 `blocked`、`inspectionFailed`、"Unknown-origin tasks were destroyed" 三段专门文字，都要改。
- **契约**：`session-close-blocked` 删；`session-close-returned`（请求里带 `returnTasks`，改成不带参数）、`-discard`、`-partial`、`-inspectionFailed` 四份重新导出。
  设备端生成处 `WireContractTest.kt:1138-1171`；主机端表 `test_wire_contract.py:166-171`、用例 `:1517` 起。
  测试量：设备端 `DisplayTasksTest.kt` 约 34 处、`ActivityLaunchTest.kt` 约 10 处；主机端 `test_display.py` 约 12 处、`test_cli_arguments.py` 4 处。
- **漏写的 docs**：`reference/ui.md:156-167`（任务分类表和"互斥 --return-tasks/--discard-tasks 须用户选择"）、`architecture.md:33`、`reference/connection.md:70`（"任务保护拒绝回执给剩余秒数"）、`development.md:60`。

### 第 14 条：删 `open --extra`

- **已列且正确**：`ActivityIntent.kt:9-24`、`:44-47`、`:149-196`（`extra` 解析实为 `:151-196`）；`actions.md:183`、`:190`。
- **漏写**：设备端 `ActivityIntent.kt:34`（字段）、`:43`（`forEach putInto`）、`:52`（允许的字段集合）、`:54`（只给附加数据用的十进制正则，确认后删）、`:82`。
  主机端 `activity_intents.py:18`、`:29-95`（`extra_value`、`parse_extra`）、`:175-190`、`:205`（`requested.intent.extraCount`，这是 `--json` 可见字段，随之消失）；`ui_commands.py:1223-1230`、`:1259-1261`。
  指引 `actions.md:186-187`（附加数据类型）、`:190-191`。docs `reference/ui.md:146`（浮点数跨端传输）、`:148`（`ACTION_SEND`）。
- **契约连带大**：9 份 `open` 样本（`open-alias`、`-delivered`、`-landing-error`、`-virtual`、`-multiple-match`、`-unmatched`、`-pending`、`-move-existing`、`-unexpected-task-move`）的请求里都带同一组附加数据，要改请求再重新导出；设备端生成处 `WireContractTest.kt:1203`、`:1227`；主机端 `test_wire_contract.py:1450-1452`（`extraCount` 和"`Task 😀中文` 不出现在首行"——后者只靠附加数据里的中文才测得到，删后要换一个字段承载这条"不回显请求内容"的断言，例如 `--data`）。
  测试量：主机端 `test_activity_intents.py` 约 42 处，设备端 `ActivityLaunchTest.kt` 约 24 处。
- **`ACTION_SEND` 特例和 `--grant-read-uri-permission`**：`:44-47` 只从 `EXTRA_STREAM` 附加数据取地址放进 `ClipData`，没有附加数据就永远不生效，应一起删。
  `--grant-read-uri-permission` 仍有意义：它给 `--data` 的内容地址加读权限（`:48`），对应"用某个 App 打开推送进来的文件"。

### 第 15 条：原因码表删"下一步"列

- 位置 `contract/reason-codes.json`、`test_reason_codes.py` 对；测试里要删的是 `:186`（`row["actions"].strip()`），函数名 `:168` 也带 `next_actions`。
  **漏写**：`contract/README.md:6`、仓库根 `AGENTS.md:49`（"Register each new reason code and its next action"）、docs `development.md:127`（"reason-codes.json 维护当前下一步"）。
  仓库内没有其他读这张表的代码。

### 第 16 条：去掉两个补全选项

- 位置 `app.py:75`（`typer.Typer(` 构造处，加 `add_completion=False`）对。
  **漏写**：`test_global_options.py:346-347` 把 `--install-completion`、`--show-completion` 当作"不产生输出的全局选项"测，删后它们变成未知选项，这两组参数要从用例里去掉。

---

## 二、第三节 13 项

| 编号 | 位置是否准确 | 说明和"不改变可见行为"的核对 |
| --- | --- | --- |
| 维甲-1 | 准确 | `UiActions.kt` 直接取系统时钟 9 处：`:153`、`:284`、`:306`、`:328`、`:431`、`:543`、`:600`、`:702`、`:784`；公式 5 处：`:170`、`:335`、`:432`、`:786`、`:854`；`UiPostAction.kt:99`（`start` 默认值）、`:105`。正式运行两种时钟相同（`UiBudget.kt:12` 默认 `SystemClock::elapsedRealtime`），不改变可见行为。注意第一段删借用粘贴会先拿掉 `:284`、`:306`、`:328` 和 `:335`，第二段实际剩 6 处、4 处。`UiPostAction.kt:166` 也直接取系统时钟（写 `settleMs` 耗时），建议一并换。 |
| 维甲-2 | 准确 | `FillSequence` 在 `UiActions.kt:637-856`。"只被别处使用的焦点检查"是 `requireCurrentInputFocus`（`:68-95`），只被 `UiSelection.kt:41`、`:116` 调用。纯搬移。第一段删掉 `NodePasteTarget` 后，维护性评审说的"粘贴目标归位"已不存在。 |
| 维甲-3 | 准确 | 两份现成首读写法 `:174-178`、`:874-876`。三处等待是 `awaitInputFocus`、`awaitFocusedFill`、`awaitAction`；三处异常处理不同，子评审建议只收循环、首读和 `awaitNextCheck`，异常留在调用方，照做即可。 |
| 维甲-4 | 准确（行号见 `sub-reports/150` 第三节） | 7 处收尾：`:149-159`、`:205-210`、`:397-404`、`:419-450`、`:523-565`、`:593-614`、`:700-716`，grep 核对一致。3 处"派发后核对"：`setRange` `:428-440`、`sendAction` `:535-547`、`rowCheck` `:597-603`。**"完全相同"说过头了**：三处的待定原因文字不同（`rowCheck` 是 "Checked-state verification pending"，另两处 "Value verification pending"），这句在超时报"已执行到哪"时会出现在回执里，是可见的；`setRange` 用观察时间做截止并多写 `verificationSource`、`verificationCutoffMs`，另两处用整条时限。辅助函数要把原因文字和截止做成参数。另外每处的 `originalTarget` 不同（`rowCheck` 不传、`sendAction` 传不带引用的 `current`），要原样保留，第四段的链接降级依赖它。 |
| 维甲-5 | 准确 | `lostFocus` `:426-459`，死代码是 `:439`（`expected.put("focused", ...)`，最后只比 `actions`）；共同前提在 `onlyGeometryChanged` `:468-469` 和 `onlyNavigationChanges` `:379-380`，外提时注意后者那一行还带着 `target == null`，要留在原处；`:43-51` 里互为正反的是 `collectionUntil`（`:43-49`）和 `estimateNextSample`（`:51`），不是 `retryUntil`（`:50`），决定文件没写名字，实施方别弄错。 |
| 维甲-6 | 准确 | `Sessions.kt:89-99`（`admitted`）、`:101`（`acquireExistingUi` 是 `acquire` 的别名，唯一调用 `UiDelivery.kt:389`）、`:253-262`（`acquireDeviceUi`）等。没发现可见差异。 |
| 维甲-7 | 准确 | `ActivityLaunch.kt:598-601` 的 `activityLaunchFlags` 永远返回 `NEW_TASK`（它顺带调一次 `activityMoveExisting` 做参数校验，删函数时这次校验要保住或确认别处已校验）；`WorkerConnection.kt:145` 在 `synchronized` 内调 `changed()`；`DisplayTasks.kt:13-28`。注意第五段同时做第 13 条，`DisplayTaskHistory` 会去掉 `opened`，注释要按新结构写。 |
| 维甲-8 | 准确 | 直接做反射或调 `HiddenApi` 的文件确为 18 个（`AccessibilityConnection`、`ActivityLaunch`、`ActivityTasks`、`AppInput`、`ClipboardAccess`、`CollectionNodes`、`DeviceFacts`、`DisplayTasks`、`KeySequence`、`NodeFacts`、`NotificationAccess`、`NotificationOperations`、`PointerGesture`、`SystemActions`、`UiActions`、`UiBackend`、`WorkDisplay`、`WorkerService`）。"同一个成员两种写法"未逐项核。 |
| 维甲-9 | 准确 | `ui_output.py:38-103`；`:306` 无条件调 `declared_field_facts(result, "open")`；`:229-235` 与 `output.py:71-79` 逐行相同。可见行为核对：`open` 字段表里的字段只由 `ActivityLaunch.kt` 产生，限定到 `open` 不改输出。**另一处要小心**：首行 `errorMessage=` 有两种格式，`:243`、`:354` 用 `compact`，`:202` 用 `structured_json`（会把控制字符转义）；若把这几处也"合一"会改输出，维甲-9 只合 `code=`/`argument=` 那一段，不要顺手合这个。 |
| 维甲-10 | 不准（差两行） | 正确行号：`app.py:439`、`ui_client.py:177`、`job_commands.py:380`、`:443`、`coordinator.py:198`（决定文件指向各自 `try` 的开头）。可见差异：`coordinator.py:199-206` 的"未发出"分支自己构造 `Result` 并带 `data=timings`（`deviceConnectMs`），而其余四处用 `rejected()`（`protocol.py:152-155`，不带数据）。收成一个函数时必须让"未发出"分支也能带数据，否则 `--json` 少一个字段。节点类等待三处 `ui_client.py:693`、`:719-721`、`:1089-1093` 准确。`pointer_plan.py:8` 的 `COMMANDS` 无人引用，准确。 |
| 维甲-11 | 未逐项核 | 两端手抄表：按键名（`input_keys.py` 与 `KeyPlan.kt`）、动作编号（`node_facts.py:52` 一带与 `UiSemantics.kt:41` 一带）、手势上限（`pointer_plan.py` 与 `PointerPlan.kt`）。只加测试，不改产品。 |
| 维甲-12 | 准确，事实需更正 | `detekt.yml:11` 的 `LongParameterList` 没设阈值；主代码里压这条告警的注解 22 处（属实）。`ui_test_support.py:67` 是 `deliver_and_print`。夹具借用关系见第四部分第 4 条：6 个夹具里被 `WireContractTest` 借用的是 4 个（`ActivityFixture`、`KeyFixture`、`PointerFixture`、`RebuiltControlFixture`/`FocusedInputFixture` 这一对），`PasteFixture` 被 `UiReceiptTest.kt:294` 借用，`KeyFixture` 还被 `FillProgressTest.kt` 借用，`PointerFixture` 还被 `AppInputTest.kt:67` 借用。"重新导出契约"的任务命令要能在 Linux 上跑（`AGENTS.md` 里的步骤是 PowerShell）。 |
| 维甲-13 | 准确 | docs `reference/ui.md:105-117`。第四段要往同一段 `:113` 加链接降级规则，第七段又要压缩这一段，建议第四段只加一句，第七段压缩时按新规则一起写。 |

---

## 三、第五节七段的先后

1. **第一段对第二段是减负，不是阻碍。** 删借用粘贴让 `UiActions.kt` 少约 113 行（`:268-380`），维甲-1 少 3 处时钟和 1 处公式，维甲-2 不用再给粘贴目标找家。删开关事实让 `UiEffect` 少约 70 行，第三段搬 `focusedInput` 时更好读。
2. **夹具搬家（维甲-12）不必提前，也不建议提前。** 第一段删 `BorrowedPasteTest.kt` 只会弄坏两处编译：`UiReceiptTest.kt:293-305`（那条借用粘贴的用例本身也要删）和 `WireContractTest.kt:116`（`pasteResults` 那一节本身也要删）；删 `RebuiltControlFixture` 只会碰 `WireContractTest.kt:1720`、`:1723`（`check-observed-control` 本身也要删）。
   删除时顺手删掉这些引用即可。若先搬，`PasteFixture` 和 `RebuiltControlFixture` 会被搬一次再删一次。
   建议：第二段只搬剩下的 4 个（`ActivityFixture`、`KeyFixture`、`PointerFixture`、`FocusedInputFixture`）。
3. **第三段内部有先后。** 维甲-4 要把 `fill` 的 `finish()`（`:700-716`）也收进辅助函数，而第 2 条要在同一流程里加一条派发路径。建议先做维甲-4（逐处核参数、跑测试），再做第 2 条；或者让 `fill` 的收尾暂不进辅助函数。两件一起改，出错时分不清是哪一件。
4. **第三段的维甲-4 是第四段第 4 条的前提。** 链接降级只在 `originalTarget` 带进来时生效，维甲-4 必须逐处保留它（见第二部分维甲-4 行）。建议第四段补一条测试：经 `sendAction` 点一个带 `targetUrl` 的节点，标题不变时报 `unsettled`。
5. **第 2 条和第 11 条**：第五节末尾的说法成立，但第二部分第 11 条已说明，第 2 条做完后 `focusedInput` 仍有用处，"附带事实"的函数大概率不会消失。
6. **契约重新导出不止第一、三、五段。** 第一段（粘贴、开关、等待、`--extra`、可能的 `via`）、第三段（第 2 条新样本、第 9 条进度字段）、第五段（任务处置）都要；第七段维甲-11 补样本也要。
   第六段是主机端，不需要。维甲-12 的"重新导出"任务命令排在第七段，前面三次导出都只能用 `AGENTS.md` 里的 Windows 步骤；把这条任务命令挪到第二段，前面的段就能在 Linux 上一步导出。
7. **没有发现后段依赖前段未做之事的硬冲突**。第六段改首行（第 5 至 8 条、维甲-9）都在 `ui_output.py`，与第一段删 `borrowed_paste_facts`、第五段改 `app.py` 的任务摘要互不重叠。

---

## 四、第十节八条

1. **第 1 条**：事实正确。"值在哪个输入框"确实是在 `finish()` 的 `settle` 之后由 `UiEffect.apply` 算的（`UiActions.kt:700-713`）。
   "先找唯一再比较值"现有代码已经这么写（`UiEffect.kt:143` 先 `singleOrNull { 带焦点 }`，`:146` 再比值），可以照搬判断，但不要从 `fill` 里调用 `UiEffect`。
   要补的细节见第一部分第 2 条（取新界面的办法、句柄、引用、空值、只走 IME）。
2. **第 2 条**：事实正确，`UiActionsTest.kt:16-29` 断言的正是"期限已过不读平台"。补充：触发二（聚焦动作本身用掉观察时间）的期限来自 `lastInputDispatchAt = run.budget.currentTime()`（`:736`、`:772`），已经是预算时钟，测试不依赖维甲-1；触发一（核对值用掉观察时间）的期限来自 `:784-786` 的系统时钟，测试才必须先做维甲-1。
3. **第 3 条**：正确，`UiSnapshot.kt:113-115`。
4. **第 4 条**：后半句正确（`BorrowedPaste.kt:345-349`：恢复失败 `setExit(1)`，待定或未知 `setExit(3)`）。
   前半句"6 个夹具被契约测试借用"不准确，"可以提到第一段之前做"也不必要，见第三部分第 2 条。删后剩下产生"完成但退出码非 0"的地方是 `TargetManagement.kt:289`、`:292`、`ShellProtocol.kt:156`、`:166`、`AutomationCleanup.kt:79` 等，组合本身不动，属实；docs `reference/README.md:15` 举的例子是粘贴，要换一个例子。
5. **第 5 条**：正确。两端校验分别在 `ui_commands.py:335-392` 和 `UiCondition.kt:296-335`；提到 `--any-of` 的报错是 `ui_commands.py:693`、`:699`，帮助是 `:616`。设备端报错文字里没有提 `--any-of`。
6. **第 6 条**：方向正确，行号要补全：删 `ActivityLaunch.kt:458-477` 和调用点 `:446`，以及 `recordMovement` 里的 `:496`、`:500`；`DisplayTaskHistory.opened` 和 `recordOpened`（`DisplayTasks.kt:16`、`:20-27`）一起删。
   "带权限框打开的任务也要登记"走的就是 `:446` 这同一个入口（docs `ui.md:158` 有说明），删入口即可；`open` 遇权限框的落点判断不动。
7. **第 7 条**：基本正确，补充见第三部分第 6 条。
8. **第 8 条**：与工作记录核对一致（`sub-reports/154`、`152`、`150` 的分歧如所述）。
   另外 `sub-reports/152` 第 1.2 条还建议删 `ActivityLaunch` 里三次重复的 `moveExisting` 校验，本文件没有收，这一条和维甲-7 删 `activityLaunchFlags` 相关，实施方删函数时会碰到其中一次校验。

---

## 五、建议补进第十节的提示

1. **删 `--via` 要先定线上还发不发 `via`。** 设备端 `KeyPlan.kt:56` 拒绝缺 `via` 的 `type`，`UiRun.kt:68` 对缺字段直接抛异常，`UiPostAction.kt:244` 用它决定观察基线，`SystemActions.kt:103` 把它写进结果，主机端 `ui_output.py:157-160` 把它印进首行。
   最省的做法是主机端去掉选项、线上仍固定发 `via:"keys"`。
2. **删 `--any-of` 时改写而不是删除 `screen-change-directory-without-scope` 样本**，它的请求用了 `anyOf`，守的是 `--screen-change` 自己的一条规则。
3. **删 `--extra` 会改 9 份 `open` 样本的请求**，并丢掉 `test_wire_contract.py:1452` 那条"请求里的中文不进首行"的保护，要换一个字段承载；`requested.intent.extraCount`（`activity_intents.py:205`）随之从 `--json` 消失。
4. **第 13 条另有两处可见输出要一起改**：首行摘要 `app.py:255-310`（按六类打印数量和包名）；会话到期原因里的任务记录 `SessionExpiry.kt:19-37`（按四类分组）。`externalTasks` 原因码删掉。
5. **第 2 条的判断不能只靠"值相等"**。建议加两条：新输入框在动作前的快照里不存在或值不同；原输入框在新界面里已经找不到，而不只是看不见。补发只走 IME 动作，不按回车。值为空的排除要新写，现有代码里没有。
6. **第 2 条完成时 `fill` 这一步要改记成"已核对一致"**，并把核对对象写成新输入框；否则主机端 `change_summary`（`ui_output.py:494-505`）会因为 `verification=unobservable` 把首行写成 `change=unknown`，和结果词"完成"矛盾。
7. **第 8 条的 `change` 要在进入 `print_delivery` 之前写进 `result.data`**，因为 `--json` 不经过 `result_line`（`ui_client.py:1134-1135`），交付失败时还有 `app.py:1076` 那条输出路径；`result_line` 只读不写，缺字段时自己算，契约测试里 17 处 `result.wire() == before` 才不受影响。
8. **第 4 条的标题比较**：截断（`titleTruncated`）或前后都没有标题时不降级，与 `PostActionFactsTest.kt:270-271` 一致；只认被点节点自己的 `targetUrl`。
9. **第 5 条只按 `--url` 判断**，不能按"没有包名"判断，否则 `open-alias` 等 5 个完成样本会开始打印处理者；打印 `handler` 里的包名，不打印整个对象；`test_wire_contract.py:1426` 改后不会失败，要补测试。
10. **维甲-4 的三处"派发后核对"并不完全相同**（原因文字和截止不同），维甲-10 的"未发出"分支在 `coordinator.py:199-206` 带 `deviceConnectMs`。两处合并都要把差异做成参数，否则会改 `--json` 或超时回执。
11. **第 9 条只动手势的计数**：按键已经从 0 数；手势的 `syncReturned` 不是重复字段，不能和按键的一起删。
12. **第 15、16 条各有一处测试或说明会失败或过时**：`AGENTS.md:49`、`contract/README.md:6`、docs `development.md:127` 讲"下一步"列；`test_global_options.py:346-347` 用了两个补全选项。
13. **行号会漂移**：决定文件的行号都是 `89c9675` 的。第一段删掉 `UiActions.kt:268-380` 之后，第三段引用的 `:654`、`:743`、`:803-855`、`:1078-1094` 都会前移约 113 行，第二段搬文件后更会换文件。实施方应按函数名找，不要按行号改。
