# 172：第十轮决定文件的源码位置、连带和可行性核对

## 1. 一句话结论

决定文件的位置和原文**绝大多数是对的**，可以交给实施方。但有四处应当在交出前补一句，否则实施方容易改歪：
- **第 18 条**：现在的"等目标就绪"有**两种**到期出口，只有一种丢了原因（172-1）。"同样写法的等待"一共**四处**，不是三处：还有按选择条件找目标的那段等待（`UiActions.kt:576-615`，172-2）。
- **第 19 到 25 条**："约 50 行"不现实。只替换 `UiBackend.platform(...)` 不够：采样那条路直接读私有字段，节点读取还要碰 Android 桩类。产品代码粗估要 100 到 180 行（172-3）。
- **第 15 条**：`.;` 除了"后面接设备或会话来源"，还有一处是通知读取后面接 `errorMessage`。我实际跑出来了（172-4）。
- 第九节第 4 条"三个入口共用 `task_disposition_summary`"不准，现在只有关闭走它（172-5）。

不需要问用户的新冲突有一项半，见第 5 节。

## 2. 核了什么、怎么核的

- 打开 `$S/r10/prod`（`69ce112`）、`$S/r10/docs`（`fa2f130`），逐条核了第 1 到 18 条的行号和原文。又按原文的关键词把 skills、docs、主机测试、契约样本、Kotlin 测试都搜了一遍，找副本。
- 读了 `UiEffect.kt`、`FillSequence.kt`、`FocusedInput.kt`、`UiActions.kt`（440-760 行）、`UiBudget.kt`、`UiPolling.kt`、`UiSignals.kt`、`UiBackend.kt`（相关段）、`UiPostAction.kt:87-140`、`UiCondition.kt:438-462`、`FreshNodes.kt`，以及测试 `FocusedInputFixture.kt`、`UiActionsTest.kt`、`WireContractTest.kt` 的相关段、`android/app/build.gradle.kts`。
- 主机端实跑：在 `$S/r10/run` 用 `python -I` 跑了自己写的脚本 `$S/agents20/tmp-172/semi.py`。复现了 `.;` 的两种情形和"处理者为空值就崩"。

## 3. 逐条表

| # | 位置是否正确 | 连带 | 问题和建议改法 |
| --- | --- | --- | --- |
| 1 | 对。docs `testing/cases.md:34`（"任务四分类及用户选择 return/discard"）；`reference/connection.md:70`（"status 和任务保护拒绝回执给剩余秒数"） | 同一行 `cases.md:34` 还有"idle 到期"，那是会话空闲到期，要留着。docs `reference/ui.md:160` 已经是新说法，可以照着它写 | 没有问题 |
| 2 | 对。`reference/jobs-files.md:102`。`HostTransfer`、`TransferIo`、`FileTarget` 全仓都搜不到；`ShellJob`、`TransferHandle`、`NativeFiles` 存在 | 可以换成：主机端 `androidctl/src/androidctl/file_jobs.py` 的 `FileJob`（协调和本地发布）、`user_files.py`（身份和发布）；设备端 `TransferHandle.kt`、`NativeFiles.kt`、`DurableFile.kt` | 建议在表里给出这几个候选，免得实施方再编一个名字 |
| 3 | 对，见第 4 节 | — | — |
| 4 | 对。`ui_commands.py:1205-1206`："…submit the same focused target once." | 没有测试断言这句帮助。指引 `actions.md:162-178` 讲自动补发，新帮助不要和它冲突 | 没有问题 |
| 5 | 对。`input.md:3-4`（fill 和 type 的分工）、`:7-11`（剪贴板组合）、`:52-55`（"An unmappable string is wholly not sent…no alternate channel is selected"） | 决定写的 `:53` 落在 `:52-55` 这一段里。其他指引和 docs 里没有同样的说法 | 可以把位置写成 `:52-55` |
| 6 | 对。`input.md:7-11` | 和第四节第 3 条"写回原文要补走"是同一段。补走的结果不一致还要再改这一段，两处修改要合在一起 | 提醒实施方：这一段等剪贴板补走做完再定稿 |
| 7 | 对。`SKILL.md:62-63`（"`key` sends … to an already-focused field; `ime FIELD_REF` requests its exposed editor action"） | `input.md:15` 已经写了"already-focused original field"，不用改 | 没有问题 |
| 8 | 大致对。`actions.md` 的 fill 一节是 `:138-187`。最贴近的一句是 `:147`："Once focus or writing occurred, a rejection cannot repair/retry the whole command." | `SKILL.md:120-130` 讲 UNKNOWN 的步骤，已经有"读回执附带的界面" | 位置写成 `:145-147` 更准 |
| 9 | 位置由实施方定 | 如果放在首页，最自然的落点是 `SKILL.md:90-92`。而第 12 条也要改 `:92` 这一行 | 提醒：第 9、12 条可能改的是同一行，要一起改 |
| 10 | 对。`app.py:57-63`，只有一个定义 `DiscardTasks`，`session open`、`close`、`takeover` 三处共用（`:878`、`:909`、`:928`） | **漏了一个副本**：`displays.md:86` 的表格写着同样的意思（"Permits direct destruction, including when task inspection failed."）。docs `reference/ui.md:160` 的中文说法类似。测试只断言出现 `--discard-tasks` 这几个字，不断言帮助原文（`test_display.py:226`、`:328`，`test_wire_contract.py:1490`） | 把 `displays.md:86` 加进第 10 条 |
| 11 | 部分对。`SKILL.md:28-31` 对；`displays.md` 没给行号 | 现状核对：`SKILL.md:28-29` 已经写了"接管会归还 moved/foreign 任务"，`displays.md:98-100` 已经写了"到期直接销屏、不保护不归还"。按报告第 268 行，真正缺的是两点：一是接管时带到主屏的是**被接管会话**搬来的任务；二是到期记录里叫 `rescueTasks` 的那一组**并没有被救回**（`displays.md:102-104`）。首页 `:31` 也缺"没有归还" | 把"做到什么算完"写准：首页 `:31` 补"不归还"；`displays.md:27-29` 或 `:74-76` 补接管的那半句，`:102-104` 补"`rescueTasks` 只是记录、没有归还"。否则实施方会以为已经做完了 |
| 12 | 对。`SKILL.md:92`、`observations.md:199` | **不要删**：`SKILL.md:31-32`（Idle expiry、`status` reads idle time）、`displays.md:18-21`、`:98`、`:101`（会话空闲时长）、`connection.md:120`、`:132`、`displays.md:114` 的"Stop idle executor"（这是设备上一个按钮的名字） | 在第九节加一句：只删 `wait --idle` 的意思 |
| 13 | 对。`SKILL.md:81-82`（"returns the observed matching refs"） | `actions.md` 的 Scroll 一节（`:62-102`）要对一下，我没逐句核 | 没有问题 |
| 14 | 对。`app.py:226-233` 是 `taskDisposition` 的条件：`result.command == "session close" and result.result == "done" and state in {clear, returned, discard}` | 摘要函数 `task_disposition_summary(disposition)` 只收一个参数，只有 `:227` 一处调用。把条件里的 `== "session close"` 放宽到三条命令即可，文字输出不再依赖 target 字段。**没有**主机测试断言 open、takeover 成功时的原样输出。契约里的 `main-created`、`main-reused`、`main-taken-over`（`wire-contract.json:7395-7455`）都不带 `taskDisposition`，所以契约不变。现有的关闭测试（`test_display.py:146-229`、`:232-303`，`test_wire_contract.py:1421-1495`）不受影响。指引 `displays.md:108-109`（"JSON keeps full task details…"）改完仍然对，可以不动 | 需要**新加**一条主机测试：open --replace、takeover 成功时用摘要；部分归还、查询失败时仍是完整 JSON。第九节第 4 条要改，见 172-5 |
| 15 | 行号对，原文说法不全。`ui_output.py:449-463` 的 `unknown_facts` 有**四句**以句号结尾的话，不是三句 | `.;` 有两个来源：(a) `:217` 后面接 `output.context`（`output.py:47-67`）；(b) **通知读取**在 `:213-216` 的 `errorMessage=` 接在 `unknown_facts` 后面。我实跑出来的结果：`notifications list: UNKNOWN; …; query again.; errorMessage="Different message"`。有测试逐字断言了这些句号：`test_result_output.py:583-585`，`test_wire_contract.py:240-241`、`:1377` | 建议标准写成"首行任何位置都不出现 `.;`"，并点名 (b)。如果改法是去掉句号，上面三处测试要跟着改。另外 `job_commands.py:319` 是单独一行输出，不受影响 |
| 16 | 对。`ui_output.py:322`：`result.data.get("handler", {}).get("component")`。实跑：`handler` 为 `null` 时抛 `AttributeError` | 设备端 `ActivityLaunch.kt:211` 会把空的 `handler` 写成 JSON `null`（`Wire.kt:51-52`）。`:316`、`:321` 的 `requested`、`intent` 写法相同，但设备端总会给这两个字段 | 改成 `(… .get("handler") or {})`，再补一条主机测试 |
| 17 | 对。`UiEffect.kt:47-71`；`FillSequence.kt:277-310` | 见 172-6 | 见 172-6 |
| 18 | 对，但不全 | 见 172-1、172-2 | 见 172-1、172-2 |
| 19-25 | — | 见 172-3 | 见 172-3 |

## 4. 发现

### 确定缺陷（决定文件里的，合入前建议先改，再交给实施方）

**172-1　第 18 条：到期有两种出口，只有一种丢了原因。**
- `awaitAction`（`UiActions.kt:671-692`）和 `awaitFocusedFill`（`FillSequence.kt:313-323`）的结构都是：`while (remaining()>0) { 读 → 记 reason → awaitNextCheck }`，循环结束后 `throw Rejected("notReady", reason)`。
- `awaitNextCheck` 本身不抛超时（`UiBackend.kt:330-346`；`UiSignals.kt:116-129` 到时间就 `break`）。所以等待在两次读取之间到期时，现在报的是 **`code=notReady` 并带着原因**。`UiActionsTest.kt:75-98` 守的正是这条路。
- 丢原因的只有另一种情形：截止时刻落在读取的中间。这时超时从这些地方抛出：`UiBackend.current`（`:325-328`，经 `platform(run)` 的 `:508-509` 和 `targetInputReady` 的 `:98`）、`readOriginal` 的 `:644`、`:647`、`FreshNodes.kt:22/40/55/68/83`，最终都落到 `UiBudget.check`（`:117-121`）。
- `awaitInputFocus`（`:695-713`）走 `pollOriginal`（`UiPolling.kt:3-16`）。读完以后到期时返回 `notReady`，有原因；读到一半到期时报 `timeout`，没原因。
- 第九节提示里把 `awaitNextCheck` 列成超时的来源，不准。
- 建议标准写成："读到一半到期时仍报 `code=timeout`；这次等待里已经有过完整读取的，就把那次读到的没就绪原因附在后面。**两次读取之间到期、现在已经报 `notReady` 带原因的那条路不变**。"
- "已经完整读过"在三处都可以用一个局部标记来判断：`reason` 被某次读取赋值过。不能用"reason 不等于默认值"来判断，因为点击的原因里还会拼上建议（`:683-684`）。
- 附上的原因来自上一次读取。读取卡住时，附上的这句话不一定是当前事实，建议加"last read:"一类的前缀。

**172-2　"同样写法的等待"有四处，不是三处。**
- 第四处是 `UiActions.kt:576-615` 的 `selected()`，按 `--text`、`--name` 等选择条件找目标。写法一样：`var reason`、`while (remaining()>0)`、`ui.sample` 读到一半可能抛 `timeout`，最后 `throw notReady(reason)`。`click --text …` 这类命令都走它。
- 其他几处不同，不在这个范围里：
  - `UiCondition.kt:446-461`（`wait`）保留最后一份结果，到期语义也不同。
  - `UiActions.kt:140-163`（`reveal` 的可见检查）和 `awaitValue`（`:487-527`）把异常收进事实里，不抛出来。
  - `UiScrollUntil.kt:97` 没有这种循环。
  - 没有找到单独叫 `UiSelection` 的循环。
- 决定文件第八节第 1 条应当明确：第四处收还是不收。我倾向**不收**，理由是用户说"只修这一轮发现的"，天气题碰到的是第二处。如果不收，要写进"明确不收"，免得实施方顺手改了。

**172-3　第 19 到 25 条的口子做不到约 50 行；最可能卡在下面三处。**
- (a) `UiBackend.platform(run)`（`:503-506`）返回具体类 `AccessibilityConnection`，不是接口。采样又在 `prepareCollection` 里直接读私有字段 `requireNotNull(platform)`（`UiBackend.kt:456`），不经过 `platform(run)`。**只替换 `platform(...)` 盖不住点击收尾的采样**（`UiPostAction.settle` 经 `ui.sample` 走到 `TreeCollector`）。
- (b) 读取要碰 Android 桩类。测试依赖只有 json、junit、icu4j（`build.gradle.kts:266-268`），没有 Robolectric，也没有 mock 库。`readOriginal` 用 `AccessibilityWindowInfo.id/isFocused`、`FreshNodes` 用 `AccessibilityNodeInfo.refresh` 等方法；`FillSequence.kt:293` 有静态的 `AccessibilityNodeInfo.obtain`；`requireCurrentInputFocus` 有 `node.findFocus` 和 `HiddenApi`（`FocusedInput.kt:95-107`）。这些在 JVM 测试里都不能直接跑：现有测试只用无参构造的空节点，从不调它的方法。
- (c) 时钟：`UiBudget` 可以注入时钟，但 `UiBudget.pause` 调 `SystemClock.sleep`（`:126`）。测试替身 `android/os/SystemClock.java` 只有 `elapsedRealtime` 和 `uptimeMillis`，没有 `sleep`。走到 `awaitNextCheck(check=null)` 就会出错。`UiSignals.await` 是按真实时间 `gate.wait` 的。
- 所以口子的切点只能放高一层：把"读原节点得到 JSON、派发动作、查当前输入焦点、取一份界面样本"做成一个小接口，由 `UiActions`、`FillSequence`、`UiPostAction` 调用。
- 粗估：产品代码 100 到 180 行（接口约 15 行；`readOriginal`、`invokePlatform`、`requireCurrentInputFocus`、`sample`、`obtain` 五六个调用点各改几行；默认实现把现有代码搬进去）；测试 300 到 600 行。依据是上面列的调用点数量：`FillSequence.kt` 里碰平台的有 `:135/144/153/166/180/197/223/248/280/293/295/299`，点击收尾还要加上 `finishAction → settle → sample`。
- 能复用的夹具：`UiTestSupport.kt` 的 `sampledTree`、`node`、`testActions`；`FocusedInputFixture.kt` 的节点和参数（其中按顺序手工调用进度的写法要换掉）；`UiActionsTest.kt:149-156` 的 `TestContext`；`snapshots.install(SnapshotAssembly(...))` 的装树方式；`PostActionFactsTest`、`UiSnapshotTest` 里构造同标题链接的样本。`ActivityFixture.kt` 是给 `open` 用的，帮不上。
- 第八节第 2 条已经写了"实际明显更大时写明行数和原因"，这条够用，但可以把 50 改成"约 100 到 200"，免得一开始就算偏离。

**172-4　第 15 条漏了一个来源**：通知读取的 `errorMessage`（`ui_output.py:213-216`），见第 3 节表格。

**172-5　第九节第 4 条不准。** 三个入口共用的是 `render_summary`（`app.py:206`），`task_disposition_summary` 现在只有关闭会调到（`:227-229`）。应改成"三个入口共用 `render_summary`，只放宽 `:227-232` 的条件"。

### 设计取舍

**172-6　第 17 条的机理和标记。**
- 撤销时实际发生的事：`submitRelocated` 在 `settle` 的检查里选中候选框（`FillSequence.kt:280-290`），再重读，判定不合格。可能的出口有：`relocatedInputVerification` 返回空，抛 `Rejected("changed", subject="selection")`（`:296-298`）；`requireCurrentInputFocus` 抛 `inputFocus`（`FocusedInput.kt:92-97`）；`readOriginal` 抛 `inputFocus`、`changed`、`covered` 等。这些都经 `progress.fail(SUBMIT, …)`（`:303-305`），提交一步记成"没发、**带 error**"。
- 撤销之后，`settle` 得到的那份观察被原样传给 `finishAction`（`:309`）。`UiEffect.focusedInput` 只看"填写一步 UNKNOWN、已发、无法观察"和"提交一步没发"（`UiEffect.kt:55-69`），所以会在同一份界面里又找到那个框，给出 `next=ime`。
- 主路"没找到候选"时，提交一步保持默认，即没发、**没有 error**（`:290`）。所以"提交一步没发而且带 error"可以把两种情况分开，**不用新增字段，也不用新增原因码**。契约样本 `fill-focused-input` 的提交一步没有 error（`wire-contract.json` 的 2164 行附近，生成它的是 `WireContractTest.kt:1640-1645`），`fill-relocated-submit` 是成功路。两个样本都**不会变**，主机端 `ui_output.py:346-361` 也不用改。
- 代价：
  - 选中候选以后在预算耗尽时也带 error（`timeout`），也会被挡掉。按"已判定合格、又在最后重读被撤销"的说法，超时不算撤销。可以只排除 `code=timeout`，也可以一并挡掉。我倾向一并挡：预算已经没了，再给 `next=ime` 也赶不及核对。
  - 另一条做法是 `FillSequence` 向 `finishAction` 传一个内部标志，不进回执，更明确，但要改 `finishAction` 的参数。
  - **不要新增回执字段**，否则要重新导出契约。
- 主机端那条测试（第八节第 4 条）只能断言"设备没给 `action` 时首行没有 `next=ime`"，守不住设备行为，价值有限。

### 证据不足

- 第 13 条：`actions.md` 的 scroll 一节是否也有"返回匹配的引用"这类说法，我没有逐句读。

### 可选建议

- 第 10 条改完以后，docs `reference/ui.md:160` 那句中文可以对一下，但不在清单里，不改也行。

## 5. 问-乙、第九节、顺序

**问-乙**：docs `development.md:42-51` 核过，决定文件的描述准确。
- 一共六步（`:46-51`）。第 1 到 3 步已经过去：第 3 步写的"再做第十轮完整评审"已经做了。
- 第 4 步（拆提交）、第 5 步（私有分支和真机，`:50` 链接到 `testing/cases.md#合入前真机检查`，标题在 `cases.md:15`）、第 6 步（0.5.0 覆盖安装）都还没发生。
- docs 里没有别处链接这一段，`#本批交付` 搜不到。段首 `:44` "本批继续追加提交，保持 0.4.0" 对收口仍然成立。
- 补充一点：第 4 步写的前提是"第十轮没有挡合入的问题，且用户决定不再开新的一批"。收口之后多了"评审方核差量"这一步，选 A 时可以顺手写进去，不然这一步在 docs 里是缺的。

**第九节应当补的提示**（只列会改歪的）：
1. 第 18 条：两种到期出口，`notReady` 带原因的那条不动（172-1）；第四处等待收不收（172-2）。
2. 第 12 条：会话空闲时长和"Stop idle executor"不要删。
3. 第 10 条：`displays.md:86` 要跟着改。
4. 第 11 条：首页的接管半句已经有了，缺的是"被接管会话的任务"和"`rescueTasks` 不等于救回"。
5. 第 15 条：两个来源；逐字断言句号的测试有三处。
6. 第 17 条：用"提交一步没发、带 error"做标记，不加回执字段，契约不变（172-6）。
7. 第 19 到 25 条：只替换 `platform(...)` 不够，采样直接读字段；桩类和 `SystemClock.sleep` 的坑（172-3）。
8. 第九节第 4 条改成 `render_summary`（172-5）。

**应当问用户的新冲突**：
- 有一项：第 18 条是否也改第四处（选择条件找目标那段等待，`UiActions.kt:576-615`）。
  - A 不改，写进"明确不收"（我推荐）；
  - B 一起改，标准相同。
- 半项：第 17 条在超时时要不要也挡掉 `next=ime`。可以由实施方按 172-6 的倾向定，写进偏离清单，不一定要问用户。

**两组改动的顺序**：主机端小修（第 14 到 16 条）和设备端修正（第 17、18 条）没有代码上的依赖。
- 第 17 条按 172-6 的做法改，契约不变。第 18 条只改 `reason` 文字，契约里没有这类样本（`scroll-page-not-sent` 是直接调 `budget.check` 造出来的，`WireContractTest.kt:1732-1751`）。所以不用重新导出契约。如果实施方加了新样本，要两端验证。
- 帮助文字和 skills 是随主机包打进去的（`development.md:38-40`），所以主机包要重打一次，并重跑 `installed_smoke`。
- APK 只因设备端两处修正而重建。冒烟要用新 APK 和新主机包，所以应当在**两组都完成之后**做。
- "主机端小修不重建 APK"这句话说的是这三处修正本身不需要重建 APK，和第三组不冲突。

## 6. 实施方说法与事实不一致

这次核的是评审方的决定文件，不涉及实施方的说法。决定文件里不准的地方：第九节第 4 条（172-5）；第 15 条写的"三句"实际是四句；第九节第 2 条把 `awaitNextCheck` 当作超时的来源（172-1）。

## 7. 核过没问题的

第 1、2、4、5、6、7、12、13、14、16 条的行号和原文；第 10 条帮助只有一个定义；第 16 条的崩溃已经实跑复现；第 17 条的机理与第九节第 1 条一致；契约样本 `fill-*` 不受第 17 条影响；主机端不按超时原因的文字做判断（`grep "budget exhausted"` 只命中主机自己的报错）。

## 8. 没核到的

- 没有编译和运行 Kotlin，口子的行数只是按调用点估的。
- `UiPostAction.settle` 和 `TreeCollector` 采样的内部细节只读到 `UiPostAction.kt:140`、`UiBackend.kt:412-460`。
- 第 13 条的 `actions.md` scroll 一节没有逐句读。
- 没有核 docs 第 3 条以外的段落是否另有过期的说法。
