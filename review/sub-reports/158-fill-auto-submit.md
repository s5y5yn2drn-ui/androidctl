# 158：`fill` 自动补发提交，和 `fill` 整条输入链

## 1. 一句话结论

**没有"合入前必须处理"的问题。** 裁决第 1、2、9 条和维甲-3、维甲-4 在当前源码里都做到了。十六次正式运行里，Chrome 新标签页进站从上一轮约 6 条命令降到 4 条；7 次走了自动补发，全部报完成，没有一次"结果未知"。

最要紧的两点：

- **158-1（合入前建议，改动小）**：如果新输入框在样本里合格，但最后一次新读发现它不再合格，回执一边写"提交没发，新输入框已不合格"，一边又给出 `next=ime 同一个REF`，等于叫调用者去提交刚被判定不该提交的那个框。
- **158-5（证据不足）**：`FillSequence` 的编排本身，也就是"派发后等焦点第一次读"的两个调用点、补发、最后新读撤销资格，在 JVM 测试里一条都没有守住。现有测试只覆盖它调用的纯函数，以及实施方手工模拟的步骤顺序。

F1（拿缓存样本当"写前状态"）的反例记录属实。我判断在现实里要碰到它，需要好几个少见条件同时成立；真碰到了，后果是向一个本来就带输入焦点、值恰好等于调用者要提交的文字的框发一次提交，而且回执会用 `submitTarget=` 写明发给了谁。我倾向保持现状。实施方说的替代方案代价被说高了：实测 Chrome 页面采一棵树只要 61–103ms。

## 2. 核了什么、怎么核的

- 逐行读了 `69ce1123` 的 `FillSequence.kt`、`FocusedInput.kt`、`UiActions.kt`、`UiVerification.kt`、`UiEffect.kt`、`UiPostAction.kt`（`settle` 和 `SettledSamples.observe`）、`UiSnapshot.kt`、`UiPolling.kt`、`AccessibilityConnection.action`，以及主机端 `ui_output.py`。和 `89c9675` 的 `UiActions.kt` 逐处比对了 7 处收尾的参数。
- 读了 JVM 测试 `FocusedInputTest`、`FocusedInputFixture`、`FillProgressTest`（前 90 行和用例名）、`UiActionsTest`、`UiPollingTest`，以及契约样本 `fill-relocated-submit` 和手势样本。
- 原始记录：
  - `runtime/api34/commands/r9-s03-diag-016/017`（Chrome 新标签页）、`-036/042`（模式 1/2）、`-045..051`（模式 3）；
  - `verification/r9-s03-fill-diagnostic-01/evidence/mode3-{before,after}.json`；
  - 十六次正式运行全部 `cli-index.json`，以及每条 `fill`/`key`/`open` 的 `child.stdout`（用自写脚本 `tmp-158/list.py` 列出）；
  - 上一轮 `r8-*` 全部 `fill --submit` 记录。
- 在主机端用 `ui_output.result_line` 渲染了一份按源码构造的"最后新读撤销"回执（脚本 `tmp-158/render.py`）。

## 3. 发现

### 确定缺陷

**158-1　最后新读撤销资格后，回执仍给出 `next=ime 同一个REF`（合入前建议）**

- 位置：
  - `FillSequence.kt:279-289`：用 `settle` 的 `inspect` 找候选；找到就返回 false，观察立刻停在这份样本上。
  - `:295-299`：最后新读，不合格就抛错。
  - `:303-305`：记成"提交未发"。
  - `:309`：没发时，把那份停在合格样本上的观察原样带回。
  - `finish` → `UiActions.finishAction`（`UiActions.kt:446-460`）→ `UiEffect.apply` 用 `run.observation`，它仍是那份合格样本。
  - `UiEffect.kt:47-71` 的 `focusedInput` 只看"填写那一步结果未知、提交 sent=false、新框在样本里可接受输入法动作"（`:64-69`），不看提交一步有没有报错。于是它又从同一份样本找到同一个框，加上 `action=ime`。
- 可观察后果：我按源码构造这种情形的数据，交给主机端渲染，首行是：
  `fill: UNKNOWN; code=changed; subject=selection; ...; requested text is in focused new; next=ime new; ...; submit=not sent, reason="Relocated input no longer qualifies for IME submit"`
  指引（`actions.md:178`）教调用者"看到 `next=ime REF` 就照做"。如果撤销的原因是值变了，`ime REF` 命令本身不核值，会把别的文字提交出去。如果原因是焦点移走了，`ime` 会被拒，后果小。
- 概率：低。要先满足补发的全部资格，并且在样本和新读之间的几十毫秒里变了。实施方说这条路没在设备上复现（`AUTHORITY.md` F1 段末），我也没找到相关记录。
- 解决标准：最后新读已经撤销资格时，回执不再给 `action=ime`；"值在哪个框"可以保留。补一条测试：样本合格、新读不合格时，首行没有 `next=ime`。

### 设计取舍

**158-2　F1：拿缓存样本当"写前状态"（我倾向保持现状）**

- 反例记录核实属实：
  - `mode3-before.json`（序号 58）里窗口 21 只有原框 P（source `-4294967268`，值 `R9-ORIGINAL-BEFORE`，带焦点），没有 Q。
  - `diag-048` 是外部 adb 点击。
  - `diag-051` 日志显示：1,128,288ms Q 已建好并预填请求的值；1,129,220ms P 执行写入时，Q 已显示、同值、不带焦点。P 写入后被移除，Q 获得焦点，1,129,337ms Q 收到一次输入法动作，Q 自己没被写过（`setTextActions=0`）。
  - `diag-049` 回执报完成，`submitTarget` 是 Q，`baselineAgeMs=17489`。
  - 这是实施方自建的测试 App（`r9fillfixture`），不是现实 App。
- 现实里要误提交，下面这些条件要同时成立：
  1. 调用者带了 `--submit`，值不为空；
  2. 写入前，原框 P 是平台的当前输入焦点（`FillSequence.kt:312-324`，`requireInputFocus=true`）；
  3. 写入被平台接受后，P 在本次观察窗口内变得读不到：看不见、被移除、身份变了，或读取报错（`UiActions.kt:510-524`，这些都算"不可观察"）；
  4. 同窗口、同包里，有另一个框 Q 成了唯一可见、可编辑、带焦点的输入框，可用、非密码、有可用引用、声明了输入法动作，值和请求**逐字相等**（`FocusedInput.kt:6-22`、`:35-39`）；
  5. 缓存样本里这个窗口完整、所有地址可辨、Q 不在其中；或者 Q 在其中，但值可读且不同（`FocusedInput.kt:59-79`）；
  6. Q 逐字相等的值**不是**这次写入带来的，而是在缓存样本之后、写入之前由 App 自己或外界放进去的；
  7. 最后新读和平台焦点地址核对仍通过（`:295-299`）。

  第 6 条最难：调用者自己选的字符串，要在调用者思考的那几秒里，被 App 预先放进另一个本来不带焦点的框，写入后焦点还正好跳过去。我想不出常见 App 会这样做。
- 后果：向一个"值正是调用者想提交的文字、而且带输入焦点"的框发一次输入法动作。多数情况下这正是调用者要的提交。最坏情况是这个框属于另一个表单，比如同值的聊天草稿被发出去。回执用 `submitTarget=REF` 写明了真实目标，`fill` 一步也写了 `verificationTarget`，调用者能看出提交不是发给原框的。
- 缓存样本最老能有多老：**没有任何年龄限制**。`ui.snapshots.cached()`（`UiSnapshot.kt:119-124`）就是当前会话里最后一份树。它只受这几条约束：
  - 调用者的引用必须在这份树的目标表里（`UiSnapshot.kt:80-87`），所以它至少是"调用者看到原框的那份树"，之后任何会采样的命令都会替换它；
  - 连接和目标屏必须相同（`ObservedChange.kt:40-48`）；
  - 缺席证据要求该窗口完整，且所有地址可辨。

  另外，用选择器（不用引用）找目标时，`UiActions.kt:583` 会新采一棵，`before` 就是新的；引用修复时也会新采（`UiRefRepair.kt:37`）。实测年龄：诊断里是 14.0s（`diag-017`）和 17.5s（`diag-049`）；正式运行里是上一条 `click` 的观察，差不多等于模型思考时间。
- 替代方案的代价：实施方写的是"最多一棵 3 秒树"，这只是上限。原始记录里同一台机、同一 Chrome 的实际采树时间：新标签页写前那份 61ms、普通页 103ms（`diag-017`、`diag-022` 的 `effect.source.*Observation` 的 started/finished），提交后正在加载的页面 1110ms。`fill --submit` 现在整条要 2.6–4.0s（正式运行墙钟）。写前多采一棵，在典型页面上约多 0.1s。代价是固定的：每次 `--submit` 都要付，包括 Maps、GitHub 这种不会走补发的页面。而且它仍然不是原子的，只能缩短时间差，不能消除。
- 更便宜的收紧办法我看过，都不划算：
  - 写前只读一次平台输入焦点：写前 P 本来就必须带焦点，这一步拿不到"Q 是否已存在"的信息；
  - 给缓存样本设年龄上限：模型思考时间本来就有 5–20 秒，上限会把大多数正常情形挡掉，又挡不住年龄很小的反例。
- 倾向：保持现状，不加门槛。理由是第 6 条在现实中极少见，后果有限，回执里看得见；指引和 docs 已经如实说明"不保证写前缺席"。如果用户以后要"写前同值绝不补发"，再换成写前新采，代价按约 0.1s 一次来估。

**158-3　手势进度里两种计数并存（合入后可选）**

第 9 条要求统一的是 `successfulPrefix` 和 `omitted`，现在已经从 0 数（`PointerGesture.kt:312`、`:323`）。但同一个对象里，`lastReturned.number`、`inFlight.number`、`failure.number` 仍是从 1 数的"第几次尝试"（`:198`、`:234`）。契约样本 `node-touch` 里是 `number: 2`，同时 `successfulPrefix: [0,1]`，指的却是同一个事件。按键这边用的是 `index`，也从 0 数（`KeySequence.kt:17`）。这只在 `--json` 里看得到，主机端不渲染这些字段（grep 没有消费者）。要么把 `number` 改名或改成 0 起，要么在说明里写明它是尝试序号。

### 证据不足

**158-4　Maps 那次提交走的是输入法动作还是回车，没有原文**

`r9-fixed-c1-01` 第 3 条回执没有 `submitTarget`，所以提交发给的是原框 `e326583557`，走的是普通路径，不是补发（`ui_output.py:353-361` 只在提交目标不同于写入目标时打印）。这一点我从记录确认了。写入前的快照显示这个框 `+ime="Enter" focused`，按 `fillSubmitSelection`（`FillSequence.kt:6-17`）应该走输入法动作而不是回车，但这只是源码推断，因为这次只有文本回执，没有 `--json`。路线没出来（`Finding best route...`、`Can't connect`），原始记录不能区分是 App、网络还是"提交了没选中候选地点"导致的。要回答，最小验证是在同一 Maps 起点框跑一次 `--json fill ... --submit`，看 `submit.data.selected.action`。是 `ime` 就说明工具行为符合设计，路线失败与提交方式无关；是 `key` 就说明那次走了回车兜底。

**158-5　`FillSequence` 编排没有 JVM 测试守住**

- 裁决第二节第 1 条要求"两个调用点各补一条测试"。现有的是 `UiPollingTest`（共用轮询函数的首读截止）。它不检查 `FillSequence.focus`（`:153`）和 `submit`（`:223`）传了 `inputFocusDeadline()`，也不检查 `awaitInputFocus` 真的用了 `pollOriginal`（`UiActions.kt:705`）。实施方自己也承认这一点（`r9-third-implementation.md:28`、`r9-third-source-review.md:17`）。设备端由模式 1/2 补了真实触发：`diag-036/042` 和日志显示动作晚回 1.8s，超过 1500ms 局部截止后仍然完成。所以**现在的行为有设备证据**，缺的是回归保护。
- 第 5 问（"最终新读撤销资格"在 JVM 里守住了吗）：**没有守住流程**。`FocusedInputTest.finalFreshFactsMustStillQualify...`（`:119-133`）只测纯函数 `relocatedInputVerification` 返回 null。`FocusedInputFixture.submitted()`（`:51-59`）是手工按顺序调用 `FillProgress`，模拟派发，没有走 `submitRelocated` 的 try/catch 和 `:309` 的观察复用。158-1 正是这条流程里的问题，现有测试发现不了。
- 建议：给 `UiBackend`/平台读取留一个最小的假接口，至少写三条：派发后局部截止已过仍读一次；补发成功只发一次输入法动作给样本句柄；新读撤销后不发、首行没有 `next=ime`。如果测试结果是这三条都对，现在的结论就有回归保护；如果有一条不对，就是行为缺陷。

### 可选建议

- **158-6**：`requireCurrentInputFocus`（`FocusedInput.kt:93`、`UiSelection.kt:15`）的报错文字写的是 "Original target ..."。在补发路径上，被核的是新框，这句会作为提交一步的理由出现在回执里，容易误读。可以按调用方传入对象名。
- **158-7**：`performSteps` 里调用 `submitRelocated` 时，局部变量 `step` 仍是 `FILL`（`FillSequence.kt:67`、`:72`、`:79`）。如果 `settle` 或 `inspect` 本身抛错（不是 `submitRelocated` 内部 try 能接住的那段），错误会记到填写一步，不会记到提交一步。结果仍是"未知"，不会误报，只是归属不准。可以在 `:72` 前把 `step` 设成 `SUBMIT`。

## 3.1 出口表（`performSteps` → `submitRelocated` → `dispatchSubmit` → `finish`）

| 出口 | 填写一步 | 提交一步 | 整条 | 观察 | 是否如实 |
|---|---|---|---|---|---|
| 值已相等、没带 `--submit`（`:84-105`） | 完成、未发 | — | 完成，unchanged | 不观察 | 是 |
| 聚焦没完成（`:66`） | 未发 | 未发 | 按聚焦结果 | 派发过才观察 | 是 |
| 写入前或写入中抛错（`:78-79`） | 未发；已发则未知 | 未发 | 按 `aggregate` | 同上 | 是（started 在真实调用之前置位，`AccessibilityConnection.kt:120`） |
| 写入后值不同（`:203-205`、`:70-74`） | 未知 | 未发 | 未知 | 原窗口 | 是 |
| 原框不可观察、样本里没有合格新框（`:290`） | 未知（不可观察） | 未发 | 未知 | 原窗口；可能加 `next=ime` | 是（裁决本意） |
| 样本合格、取句柄/新读/焦点核对失败（`:293-299`→`:303-305`） | 未知 | 未发，带错误 | 未知，带错误码 | 停在合格样本 | **提交未发如实，但会多出 `next=ime`（158-1）** |
| 派发前 `dispatchInput` 抛错 | 未知（verifiedFill 只在 started 里写入，`:261-263`） | 未发 | 未知 | 复用 | 是 |
| 派发后平台接受/拒绝/不确定（`:265-273`） | 完成（已核对，指向新框） | 按回执分类 | 完成/失败/未知 | 从现在起新观察（`:115`） | 是；`FillProgressTest:63-86` 守住四种回执 |
| 派发后抛错（`:303`） | 完成 | sent=true → 未知 | 未知 | 新观察 | 是 |
| 原框完成、普通提交（`:213-249`） | 完成 | 焦点或值不符 → 未发，整条 failed；否则按回执 | 按 `aggregate` | 新观察 | 是 |

句柄一致性（我读了源码确认）：
- 资格节点是样本 S 里引用 R 的事实；
- 句柄是 `ui.snapshots.target(R).handle`，在同一次 `assemble` 里与 R 绑定（`UiSnapshot.kt:40-43`），`inspect` 返回 false 后循环立刻停（`UiPostAction.kt:109-111`），中间没有新样本；
- 新读用的是同一个句柄（`:295`）；
- 平台焦点地址与新读地址相同（`:299`）；
- 输入法动作发给同一个句柄（`:302`、`AccessibilityConnection.kt:116`、`:126`）；
- 回执的 `submit.selected` 和 `verificationTarget` 都是 R（`:300-302`）。

没有找到"提交已发却报未发"或者反过来的路径。

## 4. 实施方说法与事实不一致的地方

- "替代方案每次增加最多一棵 3 秒树"（`AUTHORITY.md` F1、`r9-fill-decision-sol.md:5`、`:32`）：3 秒是上限。同批原始记录里 Chrome 页面采树实测 61–103ms，交付页没有引用这组现成数据。这是说法偏重，不是事实错误。实施方在 `r9-candidate.md:26` 也写了"不能作为平均代价"。
- 其余我核过的说法和记录一致：反例时序、7 次补发全部完成、首读调用点只有源码推断、新读撤销没有设备复现、`UiPollingTest` 不等于调用点测试。

## 5. 核过没问题的

- **第 1 条（九缺-3）**：`pollOriginal` 首读用整条命令期限，之后用局部期限（`UiPolling.kt:3-16`）；`awaitInputFocus` 改用它（`UiActions.kt:705-711`）；两个调用点传 `inputFocusDeadline()`（`FillSequence.kt:153`、`:223`），期限从本次派发时刻算（`:146`、`:182`、`:326-328`）；`awaitFocusedFill` 用整条期限（`:314`）。设备模式 1/2 记录支持。
- **第 2 条的四个条件、三条安全条件、第九节第 1 条**：
  - 只在带 `--submit` 时做（`:69`）；
  - 值为空不做（`:71`、`FocusedInput.kt:35`）；
  - 先找唯一、再比较值（`FocusedInput.kt:17-20`）；
  - 同窗口、同包（`:11-12`、`:18`）；
  - 原框和新框都排除密码框（`:19`、`:35`）；
  - 只走输入法动作，不按回车（`FillSequence.kt:302`）；
  - 动作前缺席或值不同（`:59-79`）；
  - "能接受输入法动作"和给出 `next=ime` 用的是同一个判断 `UiAction.IME.ready`（`FocusedInput.kt:38`、`UiEffect.kt:66`）；
  - 填写一步改记"已核对一致"并指向新框（`FillSequence.kt:27-35`）；
  - 没确认发出就按回执报未知；
  - 没有在 `fill` 里调用附带事实代码，两边共用的是 `matchingFocusedInput`。
- **维甲-4**：7 处收尾各自的"原来的目标"、`checkedIdentityEnded`、`args` 和旧代码逐一相同（setRange 传 target、sendAction 传不带引用的 current、rowCheck 传 null、fill 传 original 和带 args）；3 处派发后核对保留了各自的待定原因文字和期限（`UiActions.kt:283-287`、`:375`、`:415-418`）。
- **第 9 条**：按键删掉了重复的 `syncReturned`（`KeySequence.kt:191-195`）；手势的 `successfulPrefix`/`omitted` 改成从 0 数；手势自己的 `syncReturned` 保留。
- **主机端**：`submitTarget=` 只在提交真的发出、且目标不同于写入目标时打印（`ui_output.py:353-361`），有测试（`test_result_output.py:34-58`）；契约有 `fill-relocated-submit` 样本。
- **指引和 docs**：`actions.md:161-185`、docs `reference/ui.md:67-69` 都如实写了"比较的是样本，不证明写前缺席""最终新读仍要通过""不走回车""新 REF 可能只是历史引用"，没有说成保证。
- **真实收益**：
  - 上一轮 `r8-new-06/07/08/09/10`、`r8-revised-date-01`、`r8-targeted-longpage-01`、`r8-targeted-web-entry-01` 共 8 次 `fill --submit` 全是"结果未知"，进站要 snapshot、click、click、snapshot、fill、ime 共 6 条；
  - 这一轮 boe、met、rail、weather、longpage、new-06 都是 snapshot、click、click、fill 共 4 条进站，new-06 后来又走了一次补发，合计 7 次，全部完成，耗时 2.6–4.0s（上一轮未知回执为 2.6–3.8s）。
  - 首行原文，例如：`fill: done; change=loading at content (page may still be transitioning); submitTarget=e560987970; fill=done, verification="matches", actualValue="https://www.bankofengland.co.uk/..."; submit=done`（`r9-web-boe-01` 第 4 条）。
  - 普通原框提交（c2 两次、met 第 6 条、new-06 第 18/22 条、new-04、c1）都没有误走补发。
  - weather 第 12 条的"未知"属于 F2（聚焦后名字变化），不是补发路径。
- `@Suppress("DEPRECATION")`（`FillSequence.kt:276`、`FocusedInput.kt:86`）只用于 `obtain`/`recycle`，与 `UiActions` 类级别的写法一致，合理。

## 6. 没核到的

- F2（聚焦后名字变化导致 weather 第 12 条未知）只看了回执，没有评审实施方的取舍。
- `FillProgressTest` 第 88 行以后的各用例只看了名字，没有逐条核断言。
- `PointerGestureTest` 和 15 份手势/按键契约样本只抽看了 `node-touch` 一份。
- `requireCurrentInputFocus` 里 `findFocus` 在 Chrome 虚拟节点上的平台行为，只能按 AOSP 源码理解，没有设备证据单独核对。
- `FillSequence` 和 `FillProgress` 有没有更简单的写法：`sent` 标记在 `started`、`record`、`pending`、`withStep` 四处维护，是最难读的部分，但有 `FillProgressTest` 覆盖。我没有把握提出更简单又不改语义的方案，所以不提。
